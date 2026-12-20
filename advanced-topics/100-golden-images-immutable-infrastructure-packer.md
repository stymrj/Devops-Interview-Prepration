# Golden Images & Immutable Infrastructure with Packer Interview Preparation Guide

*How to Answer Golden Image and Immutable Infrastructure Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [The Core Idea](#the-core-idea)
2. [Building Images with Packer](#building-images-with-packer)
3. [Rollout, Rollback and Lifecycle](#rollout-rollback-and-lifecycle)

---

## The Core Idea

### Q1: What is a golden image, and why do teams build one?

**How to Answer:**

"A golden image is a pre-built, tested machine image — an AMI on AWS — with the OS patched and my common agents and runtime already installed. I build it once in a pipeline instead of configuring every server after it boots. That makes launches faster and, more importantly, identical: every instance starts from the exact same known state. When I need a change, I build a new image version rather than editing running servers."

**Key Point:** "Build the machine once, test it, then launch copies of it."

---

### Q2: What does immutable infrastructure actually mean?

**How to Answer:**

"It means I never modify a running server — no SSHing in to patch it or tweak a config by hand. If something needs to change, I build a new image, roll it out by replacing instances, and terminate the old ones. The opposite is mutable infrastructure, where servers drift apart over months of small fixes until nobody can recreate them. Immutability trades slower change for predictability, and in production I take predictability every time."

**Key Point:** "Replace servers, don't repair them — that is the whole idea."

---

### Q3: How is Packer different from Terraform and Ansible?

**How to Answer:**

"I explain it as three different jobs. Packer bakes the image, Terraform provisions infrastructure from that image, and Ansible configures machines. They overlap a little — Packer can run Ansible as a provisioner during the build, and Terraform can pass user data at launch. My rule is simple: anything that should be identical on every instance goes in the image, anything environment-specific comes in at launch time."

**Key Point:** "Packer bakes, Terraform provisions, Ansible configures — don't blur the three."

---

### Q4: What goes into the image, and what must never go in?

**How to Answer:**

"In go the patched OS, language runtimes, monitoring and security agents, and hardened system settings — the boring base every service shares. Never in: secrets, API keys, environment-specific config, or application data, because an image gets copied, shared and snapshotted, so anything baked in effectively leaks. Secrets and per-environment values I inject at boot from a secrets manager or instance metadata. I also clean machine identity — SSH host keys, machine-id, logs and shell history — so clones don't share an identity."

**Key Point:** "Bake the base, inject the secrets at boot, scrub the identity before snapshotting."

---

## Building Images with Packer

### Q5: Walk me through a basic Packer template.

**How to Answer:**

"A template has three parts: the plugins I need, a source block describing the builder, and a build block with provisioners. For AWS the source is `amazon-ebs`, which launches a temporary instance, provisions it, snapshots it into an AMI and cleans up. I pin plugin versions and run `packer init`, `packer fmt` and `packer validate` in CI before any build. The template lives in Git, so image changes go through the same review as code."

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
  ami_name      = "app-base-{{timestamp}}"

  source_ami_filter {
    filters = {
      name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"] # Canonical
  }
}

build {
  sources = ["source.amazon-ebs.app"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
    ]
  }
}
```

**Key Point:** "Plugins, source, build — and validate the template in CI before building."

---

### Q6: Why pin the source AMI instead of always taking the latest?

**How to Answer:**

"`most_recent = true` is convenient, but it means my image can change underneath me when the vendor publishes a new base — a build that passed yesterday fails today for no visible reason. For anything serious I pin the exact source AMI ID, or at least record which one a build used in the manifest. Then upgrading the base is a deliberate pull request I can test, not a surprise. I still rebuild regularly so pinning doesn't become an excuse to run an old, unpatched base."

**Key Point:** "Pin the base image so upgrades are deliberate, then rebuild on a schedule."

---

### Q7: How do you test an image before it reaches production?

**How to Answer:**

"I test at three levels. First, the build itself fails if provisioning fails, and I add a shell provisioner that asserts the basics — packages present, services enabled, no leftover secrets. Second, I run checks like Goss or Testinfra against the built image, plus a vulnerability scan, before tagging it as approved. Third, I launch it in a staging environment and run a smoke test, because an image that boots is not the same as an image that serves traffic."

**Key Point:** "Assert in the build, scan the result, then smoke-test a real launch."

---

### Q8: How do you version and name images so rollouts stay sane?

**How to Answer:**

"Every image gets a unique, sortable name with the build date or a version — never a reused name like `app-latest`, because then I can't tell what an instance actually launched from. I tag images with the Git commit, build ID and owner, and use Packer's manifest post-processor to record the AMI ID as a build artifact. Terraform then consumes that exact ID through a variable or a data source filtered by tag. If I can't trace an instance back to a commit, my versioning has failed."

```hcl
post-processor "manifest" {
  output     = "manifest.json"
  strip_path = true
}
```

**Key Point:** "Unique names, commit tags, and a manifest — every instance traceable to a build."

---

## Rollout, Rollback and Lifecycle

### Q9: How do you roll out a new image without downtime?

**How to Answer:**

"I don't upgrade instances in place — I point the launch template at the new AMI and let the Auto Scaling group replace instances gradually with an instance refresh. New instances must pass health checks before old ones drain, and I keep a minimum healthy percentage so capacity never dips. For extra safety I roll to a small percentage first and watch error rates before continuing. The same pattern works with a blue-green setup: new fleet, shift traffic, keep the old fleet warm until I'm confident."

**Key Point:** "New AMI in the launch template, gradual instance refresh, health checks gate the rollout."

---

### Q10: What's your rollback plan when a new image is bad?

**How to Answer:**

"Rollback is the strongest argument for immutability: the previous image still exists, so I point the launch template back to the old AMI and refresh again. There's no un-patching or config archaeology on live servers. The catch is data — if the new version migrated a database schema, rolling back the image alone won't save me, so I keep schema changes backward-compatible. I also never deregister the last known-good image until the new one has baked in production for a while."

**Key Point:** "Rollback means relaunching the previous image — keep it until the new one proves itself."

---

### Q11: How often do you rebuild, and how do you handle patching?

**How to Answer:**

"I rebuild on a schedule — weekly is common — and immediately when a critical CVE lands in the base OS or a baked package. Patching means building a fresh image and rolling it out, not running `apt upgrade` on live servers, because then the fleet drifts from the image again. The schedule matters because an image pipeline nobody runs is just documentation. I also alert when the running fleet's image age crosses a threshold, so stale images become visible before an auditor finds them."

**Key Point:** "Rebuild weekly and on critical CVEs; patch by replacement, never in place."

---

### Q12: What are the downsides of golden images?

**How to Answer:**

"Honestly, there are a few. Builds take time, so the feedback loop is slower than editing a server. Images multiply — old AMIs and their snapshots cost money and need lifecycle cleanup, deregistering images and deleting snapshots on a retention policy. There's also a temptation to bake too much in, until one giant image serves every team and changes become scary. And for containers, the same idea applies to base images, so I keep the VM image lean and let the application ship separately."

**Key Point:** "Slower feedback and image sprawl are the costs — manage retention and keep images lean."

---

### Q13: Walk me through your end-to-end image pipeline.

**How to Answer:**

"A merge to the image repo triggers CI: `packer fmt -check`, `packer validate`, then `packer build` in a sandbox account. The build provisions with Ansible, runs my assertions and a vulnerability scan, and publishes the AMI with commit tags and a manifest. Then it deploys to staging, smoke tests pass, and the image is promoted — shared to the production account and copied to the regions I need, encrypted with the right KMS key. Production rollout is a launch template update plus instance refresh, and the old image stays available for rollback until retention cleanup removes it."

**Key Point:** "Build, test, scan, promote, roll out by replacement — with the old image kept for rollback."
