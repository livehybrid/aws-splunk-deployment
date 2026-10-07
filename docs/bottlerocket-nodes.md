# Bottlerocket nodes

EKS node groups can run [Bottlerocket](https://bottlerocket.dev) instead of
AL2023, per group:

```hcl
eks_node_groups = {
  general-a = {
    instance_type     = "t3.xlarge"
    desired           = 2
    min               = 2
    max               = 3
    availability_zone = "eu-west-2a"
    node_os           = "bottlerocket"
  }
}
```

Default is `al2023`. Changing `node_os` on an existing group **replaces the node
group**.

## Why per group

Bottlerocket's attraction is a read-only root filesystem, no package manager, no
shell on the host and atomic updates with rollback: a much smaller attack
surface, which fits the TLS/private-CA hardening elsewhere in this estate.

Its cost is that node OS configuration works completely differently, and one
part of ours (NVMe instance store for the SmartStore cache) is **unverified on
Bottlerocket**. Per-group selection lets the general pools move while the
indexer groups stay on AL2023, and contains a bad roll to one group.

## The trap: cloud-init is silently discarded

`terraform-aws-eks` decides how to build user data from `ami_type`. In
`modules/_user_data/main.tf`:

```hcl
is_al2023 = startswith(var.ami_type, "AL2023_")
```

and the `cloudinit_config` data source is counted on that. With a
`BOTTLEROCKET_*` `ami_type` the count is 0, the rendered user data falls back to
`templates/bottlerocket_user_data.tpl`, and the entire optional body of that
template is `${bootstrap_extra_args}`.

So **`cloudinit_pre_nodeadm` is dropped**: `files/node-prep.sh`, the kubelet
`NodeConfig` part and `files/nvme-raid.sh` all vanish, with no error and no
warning. The node joins, reports `Ready`, and runs with transparent huge pages
on and no RAID. The module documents this for `pre_bootstrap_user_data` and
`post_bootstrap_user_data` ("Not used when `ami_type` = `BOTTLEROCKET_*`") but
not for the cloud-init inputs.

`eks.tf` therefore passes `cloudinit_pre_nodeadm = null` on Bottlerocket groups,
so there is no decoy in the plan, and feeds an equivalent settings TOML through
`bootstrap_extra_args` instead.

## What each AL2023 payload becomes

| AL2023 | Bottlerocket | Since |
|---|---|---|
| `node-prep.sh` `disable-thp.service` | `settings.kernel.hugepages.transparent.enabled = "never"` | 1.64.0 |
| `node-prep.sh` containerd `LimitNOFILE` | `settings.oci-defaults.resource-limits.max-open-files` | 1.19.0 |
| `node-prep.sh` containerd `LimitNPROC` | `settings.oci-defaults.resource-limits.max-processes` | 1.19.0 |
| `NodeConfig` `singleProcessOOMKill` | `settings.kubernetes.single-process-oom-kill` | 1.39.0 |
| `NodeConfig` `shutdownGracePeriod` | `settings.kubernetes.shutdown-grace-period` | — |
| `nvme-raid.sh` | `settings.bootstrap-commands` + `apiclient ephemeral-storage` | 1.22.0 |
| — | `settings.metrics.send-metrics = false` | — |

**Minimum version: Bottlerocket 1.64.0** (2026-07-27), when
`settings.kernel.hugepages` landed. The AMI resolves from the SSM parameter
`/aws/service/bottlerocket/aws-k8s-<ver>/x86_64/latest/image_version`, so a
fresh cluster gets a current release.

Notes on the translations that are not like-for-like:

- **THP.** Bottlerocket's own default is `madvise`, not AL2023's `always`, so
  this is a smaller change than it looks. `defrag` is left unset because it
  derives from `enabled`, and `never` maps to `never`.
- **ulimits.** The AL2023 drop-in sets `LimitNOFILE` on `containerd.service` and
  relies on containers inheriting it through containerd-shim and runc. The
  Bottlerocket settings write the rlimit into the OCI runtime spec directly,
  which is more precise. Both the `soft-limit` and `hard-limit` keys are
  required together or validation fails, which is also why they cannot be set
  with dot notation. The K8s-variant default is already soft 65536 / hard
  1048576, clearing Splunk's documented `nofile` minimum of 64000.
- **Shutdown grace.** Set explicitly rather than inherited: Bottlerocket's AWS
  default is 150s/30s
  (`sources/shared-defaults/kubernetes-aws-graceful-shutdown.toml`) while the
  settings reference still documents `0s`, and the two disagree.
- **Metrics.** `settings.metrics.send-metrics` defaults to **true**, posting to
  `https://metrics.bottlerocket.aws/v1/metrics` at boot and every six hours.
  This VPC has no NAT and no route there, so it is turned off; leaving it on
  buys nothing but a recurring failure.

## NVMe instance store

`nvme_local_storage = true` on a Bottlerocket group emits:

```toml
[settings.bootstrap-commands.k8s-local-storage]
commands = [["apiclient", "ephemeral-storage", "init", "--filesystem", "xfs"], ["apiclient", "ephemeral-storage", "bind", "--dirs", "/mnt/k8s-disks"]]
essential = true
mode = "always"
```

`init` assembles the mdadm RAID-0 across the instance-store disks and formats
it, mounting the array at `/mnt/.ephemeral`. `bind` then rbind-mounts a
subdirectory of the array onto `/mnt/k8s-disks`, which is what
local-path-provisioner (sok layer) provisions PVCs from.

Crucially the array is **not** the containerd/kubelet root filesystem. That is
the strategy `eks.tf` rejects for AL2023's `localStorage: RAID0`, because the
PVC host path then falls back to a directory on the ~20 GB root EBS volume.
Binding an arbitrary `/mnt` path is explicitly allowed: the apiserver's
`allowed_bind_dirs()` permits `allowed_prefixes = {"/mnt/"}` alongside the
package-contributed exact list, excluding only `/mnt/.ephemeral`.

`mode = "always"` because the bind has to be re-made on every boot; `init` is
idempotent and detects an existing array and filesystem. `essential = true` so
a node with no usable instance store fails loudly rather than silently handing
local-path-provisioner the root volume.

!!! warning "Unverified: SELinux"

    The bind is mounted with no `context=` option and its subdirectories are
    created by the apiserver (`api_t`). Whether a local-path-provisioner helper
    pod in `container_t` can write to `/mnt/k8s-disks` has **not been tested on
    a live node**. Verify this before pointing
    `sok_indexer_nvme_var_storage` at a Bottlerocket indexer group.

## Getting a shell, and SSH

!!! warning "SSH over SSM hangs by default"

    Bottlerocket ships **no SSH server and no shell**: "To improve security,
    there's no SSH server in a Bottlerocket image, and not even a shell."
    `AWS-StartSSHSession` only proxies TCP to port 22, so with nothing
    listening it stalls with no error. Any `ssh -o ProxyCommand=...
    AWS-StartSSHSession` command that worked against AL2023 will appear to
    hang here.

Use a plain session instead, with no `--document-name`. It lands in the
**control** host container, which is enabled by default and runs the SSM agent
(`AmazonSSMManagedInstanceCore` is already on the node role):

```sh
aws ssm start-session --target <instance-id> --region eu-west-2
```

From there, `apiclient` manages the host and `enter-admin-container` gets a
full shell on demand without any of the settings below.

### Re-enabling SSH for a jump host

The reason to want SSH back is usually tunnelling to a private or
CIDR-restricted EKS API, which is what `k8s_proxy_url` consumes. Two ways, and
they compose:

**EC2 Instance Connect (preferred).**

```hcl
eks_bottlerocket_admin_ec2_instance_connect = true
```

The admin container image bundles `ec2-instance-connect`, so this just points
sshd's `AuthorizedKeysCommand` at it. Nothing long-lived goes into user data,
the pushed key expires in about 60 seconds, and who may connect becomes an IAM
question rather than a node roll:

```sh
aws ec2-instance-connect send-ssh-public-key --instance-id <id> \
  --instance-os-user ec2-user --ssh-public-key file://~/.ssh/id_ed25519.pub
ssh -D 1080 -o ProxyCommand="aws ssm start-session --target %h \
  --document-name AWS-StartSSHSession --parameters portNumber=%p" ec2-user@<id>
```

You need `ec2-instance-connect:SendSSHPublicKey` on your own principal. The node
role needs nothing, though the admin container does read IMDS to validate the
signed key, which the hop limit of 2 on these node groups already permits.

**A static key.**

```hcl
eks_bottlerocket_admin_ssh_keys = ["ssh-ed25519 AAAA... you@example.com"]
```

Useful when you cannot reach the EC2 Instance Connect API, or want a break-glass
key independent of IAM. Keys go in the container's `user-data` rather than via
an EC2 key pair, because it reads IMDS only when that user-data is unset: no
`key_name` on the node groups, and no private key for anyone to hold.

Either setting enables the admin container. Setting both is valid, not a
conflict: `start_admin.sh` handles `authorized-keys`, `trusted-user-ca-keys` and
the EIC command in three separate `if` blocks with no `else`, and only warns
when none of them is set.

```hcl
k8s_proxy_url = "socks5://127.0.0.1:1080"
```

Leave both off unless you need the tunnel. An sshd on every node gives back a
good part of why Bottlerocket is worth picking, and for a single endpoint
`AWS-StartPortForwardingSessionToRemoteHost` tunnels with no admin container at
all. It forwards one TCP port rather than offering a SOCKS proxy, so it suits a
direct `kubectl` more than it suits `k8s_proxy_url`.

## Checking it worked

From the control container:

```sh
# The settings that actually applied, including the EKS-merged cluster block
apiclient get settings.kernel.hugepages settings.kubernetes settings.oci-defaults settings.metrics

# Version, if a setting appears to have been ignored
apiclient -u /os

# The ephemeral array
apiclient ephemeral-storage list-disks
apiclient ephemeral-storage list-dirs
```

An empty `settings.kernel.hugepages` on a node that should have it is the
signature of a Bottlerocket older than 1.64.0, not of a Terraform problem. An
empty `settings.kubernetes` means the EKS-merged cluster block never landed,
which is a node that boots perfectly and never joins.

For anything needing the actual filesystem or journal, take the shell:

```sh
enter-admin-container
# then, as root:
cat /sys/kernel/mm/transparent_hugepage/enabled
findmnt /mnt/k8s-disks
journalctl -u kubelet --no-pager -n 100
```

`apiclient exec admin <cmd>` does the same in one line, but only once the admin
container is running, so `enter-admin-container` (or
`eks_bottlerocket_admin_ssh_keys`) has to come first.

## No internet egress

Everything a Bottlerocket node needs at boot is reachable through the endpoints
the account layer already creates:

- **Host containers** are *not* ECR Public. They come from the regional private
  registry (`328549459982.dkr.ecr.<region>.amazonaws.com/bottlerocket-control`),
  covered by the `ecr.api` and `ecr.dkr` interface endpoints and the
  `prod-<region>-starport-layer-bucket` allowance in the S3 gateway endpoint
  policy. The node role already has `AmazonEC2ContainerRegistryReadOnly`.
- **No `al2023-repos` equivalent is needed.** Bottlerocket has no package
  manager, so the S3 endpoint statement that exists for `dnf install mdadm`
  becomes moot for these groups (keep it while any AL2023 group remains).

**In-place updates are not configured, deliberately.** Bottlerocket ships no
updog timer or service, so nothing polls for updates on its own: `updog` runs
only on `apiclient update check` / `apply`, or when the
[Bottlerocket update operator](https://github.com/bottlerocket-os/bottlerocket-update-operator)
asks the node API. This estate replaces nodes rather than patching them, so
there is no TUF egress to provide for.

If in-place updates are ever wanted, note that the default
`https://updates.bottlerocket.aws` is a CloudFront distribution and cannot be
reached through an S3 gateway endpoint (only the China and ISO partitions get
regional S3 URLs baked into the OS). That would mean mirroring the TUF
repository into an S3 bucket with `tuftool clone` and repointing
`settings.updates.metadata-base-url` and `targets-base-url`. It needs no signing
keys, because `root.json` is baked into the AMI at
`/usr/share/updog/root.json`, but it is a recurring job: the upstream
`timestamp.json` expires about eleven days out, and a stalled mirror reports an
expired repo.

## Harmless boot-log noise

Two lines appear in the EC2 **System log** on every node and are not a failure:

```
host-containers@control[...]: Error: Inspector API error 400: {"code":"ValidationException","message":"Resource ineligible"}
host-containers@control[...]: Inspector SBOM upload failed, continuing with container startup
```

The control container tries to push an SBOM to Amazon Inspector and the
instance is not enrolled for it. The message says what happens next. A boot
that reached `Reached target Bottlerocket final configuration complete` and
`Started Kubelet` applied its settings and started the kubelet; whether the
kubelet then *joined* is a separate question the console log cannot answer,
because kubelet logs to journald.
