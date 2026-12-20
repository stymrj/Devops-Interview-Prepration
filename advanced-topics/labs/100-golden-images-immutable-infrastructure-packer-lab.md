# Golden Images & Immutable Infrastructure with Packer — Hands-On Lab

Nine drills that turn golden-image answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Packer and Docker. Everything runs locally with the Docker builder — no cloud account, no cost. The same template shape works for AWS AMIs; only the source block changes.

```bash
mkdir -p /tmp/packer-lab && cd /tmp/packer-lab
packer version
docker version --format '{{.Server.Version}}'
```

---

## Exercise 1: Write and validate your first template

**Goal:** A minimal Packer template that passes `init`, `fmt` and `validate` (Q5).

**Steps:** Create the template, then run the three checks CI would run.

```bash
cat > app.pkr.hcl <<'EOF'
packer {
  required_plugins {
    docker = {
      source  = "github.com/hashicorp/docker"
      version = "~> 1"
    }
  }
}

source "docker" "app" {
  image  = "ubuntu:22.04"
  commit = true
}

build {
  sources = ["source.docker.app"]

  provisioner "shell" {
    inline = [
      "apt-get update",
      "apt-get install -y nginx curl",
    ]
  }

  post-processor "docker-tag" {
    repository = "app-base"
    tags       = ["v1"]
  }
}
EOF
packer init .
packer fmt .
packer validate .
```

**What you should see:** `The configuration is valid.`

**Why it matters:** Validate-in-CI is the first line of defence — a broken template should fail a pull request, not a 2 a.m. build.

---

## Exercise 2: Build the image

**Goal:** Produce a real image from the template (Q1, Q5).

**Steps:** Run the build and list the result.

```bash
packer build .
docker images app-base
```

**What you should see:** A new `app-base:v1` image, larger than plain `ubuntu:22.04` because nginx and curl are baked in.

**Why it matters:** This is the golden image idea in miniature — provision once at build time, launch identical copies afterwards.

---

## Exercise 3: Prove instances start identical

**Goal:** Show two containers from the image are the same machine (Q1, Q2).

**Steps:** Run two containers and compare what is installed.

```bash
docker run --rm app-base:v1 nginx -v
docker run --rm app-base:v1 nginx -v
docker run --rm app-base:v1 sh -c 'dpkg -l | md5sum'
docker run --rm app-base:v1 sh -c 'dpkg -l | md5sum'
```

**What you should see:** Identical nginx versions and identical package-list hashes.

**Why it matters:** "Every instance starts from the exact same known state" stops being a slogan when you can hash it.

---

## Exercise 4: Feel the mutable trap, then fix it the immutable way

**Goal:** Contrast hand-editing a running container with rebuilding the image (Q2, Q11).

**Steps:** Hand-install a package in a running container, remove the container, and watch the change vanish. Then add the package to the template and rebuild as `v2`.

```bash
docker run -d --name mutable app-base:v1 sleep 300
docker exec mutable sh -c 'apt-get update && apt-get install -y jq'
docker exec mutable jq --version
docker rm -f mutable
docker run --rm app-base:v1 jq --version   # fails: the hand-fix is gone

sed -i 's/nginx curl/nginx curl jq/' app.pkr.hcl
sed -i 's/"v1"/"v2"/' app.pkr.hcl
packer build .
docker run --rm app-base:v2 jq --version   # works: baked into the image
```

**What you should see:** The hand-installed jq disappears with the container; the rebuilt `v2` image has it permanently.

**Why it matters:** This is configuration drift in one demo — mutable fixes are invisible to the next launch.

---

## Exercise 5: Roll back by relaunching the old image

**Goal:** Practise the immutable rollback (Q10).

**Steps:** Pretend `v2` is bad. "Roll back" by running `v1` again — no un-installing anything.

```bash
docker run --rm app-base:v1 nginx -v   # previous known-good image
docker images app-base                  # both versions still exist side by side
```

**What you should see:** `v1` runs exactly as before; nothing had to be repaired.

**Why it matters:** Rollback as relaunch is the strongest interview argument for immutability — say it with this picture in mind.

---

## Exercise 6: Add build-time assertions

**Goal:** Make the build fail if the image is wrong (Q7).

**Steps:** Add a verification provisioner that asserts the basics, then break it on purpose and watch the build fail.

```bash
cat >> app.pkr.hcl <<'EOF'
# (appended for the drill — in real life this lives inside the build block)
EOF
# Edit the build block to add, after the install provisioner:
#   provisioner "shell" {
#     inline = [
#       "nginx -t",
#       "test -x /usr/bin/curl",
#       "test ! -f /root/.ssh/id_rsa",
#     ]
#   }
packer validate . && packer build .
```

**What you should see:** The build runs the assertions as part of provisioning; changing a path to something false makes the whole build fail.

**Why it matters:** An image that cannot pass its own assertions should never be tagged, shared or promoted.

---

## Exercise 7: Record a manifest

**Goal:** Trace an image back to its build (Q8).

**Steps:** Add the manifest post-processor and rebuild.

```bash
# Inside the build block, add:
#   post-processor "manifest" {
#     output     = "manifest.json"
#     strip_path = true
#   }
packer build .
cat manifest.json
```

**What you should see:** A JSON record of the build with the artifact ID and build time.

**Why it matters:** In production the manifest carries the AMI ID into Terraform — the link between "we built it" and "we launched exactly that".

---

## Exercise 8: Hunt for baked-in secrets and identity

**Goal:** Verify nothing sensitive or machine-specific is in the image (Q4).

**Steps:** Inspect the image for the things that must never be baked in.

```bash
docker run --rm app-base:v2 sh -c 'ls -la /root/.ssh/ 2>&1; cat /etc/machine-id 2>&1; history 2>&1 | head'
docker history app-base:v2 --no-trunc | head
```

**What you should see:** No private keys; and you can see every build layer in the history — a reminder that anything copied in during the build is visible to anyone with the image.

**Why it matters:** Images get copied and shared. Interviewers love asking where secrets live — the answer is "injected at boot, never baked".

---

## Exercise 9: Write the AWS version (validate only)

**Goal:** Translate the template to an AMI build without spending anything (Q5, Q6, Q13).

**Steps:** Write the `amazon-ebs` version with a pinned source AMI filter and a manifest, then validate it. Do not build unless you have an AWS account you are happy to use.

```bash
mkdir -p aws && cd aws
cat > ami.pkr.hcl <<'EOF'
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = "~> 1"
    }
  }
}

variable "source_ami" {
  type    = string
  default = "ami-0123456789abcdef0" # pin a real Canonical AMI ID here
}

source "amazon-ebs" "app" {
  region        = "ap-south-1"
  instance_type = "t3.micro"
  ssh_username  = "ubuntu"
  source_ami    = var.source_ami
  ami_name      = "app-base-{{timestamp}}"

  tags = {
    Name      = "app-base"
    ManagedBy = "packer"
  }
}

build {
  sources = ["source.amazon-ebs.app"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx curl",
      "sudo rm -f /etc/ssh/ssh_host_*_key*",
      "sudo truncate -s 0 /etc/machine-id",
    ]
  }

  post-processor "manifest" {
    output     = "manifest.json"
    strip_path = true
  }
}
EOF
packer init .
packer fmt .
packer validate .
cd ..
```

**What you should see:** `The configuration is valid.` — with the identity-scrubbing steps (SSH host keys, machine-id) visible in the provisioner.

**Why it matters:** Same three-part template, different builder. Being able to sketch this from memory is a strong senior-level signal.
