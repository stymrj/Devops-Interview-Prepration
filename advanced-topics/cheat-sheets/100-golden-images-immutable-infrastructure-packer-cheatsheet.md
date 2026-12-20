# Golden Images & Immutable Infrastructure with Packer — Cheat Sheet

## The one-liner

Build the machine **once**, test it, launch identical copies — and change it by **replacing** instances, never by editing running servers.

## Who does what

| Tool | Job |
|---|---|
| Packer | Bakes the image (AMI, Docker image, VM template) |
| Terraform | Provisions infrastructure from that image |
| Ansible | Configures machines — often run *by* Packer during the build |
| User data / cloud-init | Per-instance, environment-specific setup at first boot |

## Mutable vs immutable

| | Mutable | Immutable |
|---|---|---|
| Change | SSH in, patch, tweak config | New image, replace instances |
| Drift | Servers diverge over time | Every instance identical by construction |
| Rollback | Un-patch and hope | Relaunch the previous image |
| Feedback loop | Fast | Slower — builds take minutes |

## Template skeleton

```hcl
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = "~> 1"
    }
  }
}

source "amazon-ebs" "app" {
  region        = "ap-south-1"
  instance_type = "t3.micro"
  ssh_username  = "ubuntu"
  source_ami    = "ami-0123456789abcdef0" # pinned, not "latest"
  ami_name      = "app-base-{{timestamp}}"
}

build {
  sources = ["source.amazon-ebs.app"]

  provisioner "shell" {
    inline = ["sudo apt-get update", "sudo apt-get install -y nginx"]
  }

  post-processor "manifest" {
    output     = "manifest.json"
    strip_path = true
  }
}
```

## Commands

```bash
packer init .        # download pinned plugins
packer fmt .         # format HCL (use -check in CI)
packer validate .    # syntax + config check, no build
packer build .       # launch, provision, snapshot, clean up
packer inspect .     # show sources/provisioners in the template
```

## Bake in vs inject at boot

| Bake into the image | Inject at boot |
|---|---|
| Patched OS, runtimes | Secrets, API keys |
| Monitoring/security agents | Environment config (dev vs prod) |
| Hardened system settings | Anything per-instance or per-tenant |

Before snapshotting, scrub identity: SSH host keys, `/etc/machine-id`, logs, shell history, cloud-init state.

## Testing the image

1. **In the build** — provisioner assertions (`nginx -t`, package present, no keys on disk); failure fails the build.
2. **After the build** — Goss/Testinfra checks + vulnerability scan before the image is approved.
3. **Before promotion** — launch in staging, smoke-test real traffic paths.

## Rollout and rollback

- Point the **launch template** at the new AMI; **instance refresh** replaces instances gradually.
- Health checks gate progress; keep a minimum healthy percentage.
- Roll out small first, watch error rates, then continue.
- **Rollback = relaunch the previous AMI.** Keep it until the new image has baked in production.
- Schema migrations must stay backward-compatible, or image rollback alone won't save you.

## Lifecycle rules

- **Rebuild weekly** and immediately on critical CVEs; patch by replacement, never `apt upgrade` on live servers.
- Unique sortable names (`app-base-20261220-...`), tags for Git commit, build ID, owner.
- Manifest post-processor records the AMI ID — Terraform consumes that exact ID.
- Retention policy: deregister old AMIs **and delete their snapshots**, or storage costs creep.
- Alert on running-fleet image age so stale images surface early.
- Copy/promote deliberately: share to the prod account, copy regions, encrypt with the right KMS key.

## Traps to name in the interview

- `most_recent = true` on the source AMI — the base changes under you; pin it.
- Secrets baked into an image — images get copied and shared, so baked = leaked.
- One giant image for every team — changes become scary; keep the base lean.
- Reused names like `app-latest` — you can no longer tell what an instance launched from.
- Deregistering the last known-good image too early — no rollback target left.
