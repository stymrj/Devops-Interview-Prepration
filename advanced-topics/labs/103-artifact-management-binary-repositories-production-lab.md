# Artifact Management & Binary Repositories in Production — Hands-On Lab

Nine drills that turn artifact answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker (or Podman) and a throwaway registry. The local `registry:2` container is enough — never practise immutability or cleanup tricks on a production repository.

```bash
docker run -d --name lab-registry -p 5000:5000 registry:2
curl -s http://localhost:5000/v2/ ; echo
```

---

## Exercise 1: Push an artifact tagged by commit-style version

**Goal:** Publish one small image with a traceable tag (Q1, Q4).

**Steps:** Build a tiny image and push it under a version-like tag.

```bash
mkdir -p ~/artifact-lab && cd ~/artifact-lab
printf 'FROM alpine:3.20\nCMD ["echo","hello v1"]\n' > Dockerfile
docker build -t localhost:5000/demo:1.0.0 .
docker push localhost:5000/demo:1.0.0
curl -s http://localhost:5000/v2/demo/tags/list ; echo
```

**You should see:** The tag `1.0.0` listed for the `demo` repository.

**Why it matters:** This is the build-once, store-once habit every pipeline follows.

---

## Exercise 2: Read the digest and pin by it

**Goal:** Find the immutable digest behind a tag (Q4, Q13).

**Steps:** Ask the registry for the manifest digest, then pull by digest.

```bash
curl -sI -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' \
  http://localhost:5000/v2/demo/manifests/1.0.0 | grep -i docker-content-digest
# docker pull localhost:5000/demo@sha256:<digest-from-above>
```

**You should see:** A `Docker-Content-Digest: sha256:...` header.

**Why it matters:** Digests cannot move; tags can. Production deploys pin digests.

---

## Exercise 3: Prove a tag can be overwritten (and why that is dangerous)

**Goal:** Watch a mutable tag change under the same name (Q5).

**Steps:** Change the image, push it as the same `1.0.0`, compare digests.

```bash
printf 'FROM alpine:3.20\nCMD ["echo","hello CHANGED"]\n' > Dockerfile
docker build -t localhost:5000/demo:1.0.0 .
docker push localhost:5000/demo:1.0.0
curl -sI -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' \
  http://localhost:5000/v2/demo/manifests/1.0.0 | grep -i docker-content-digest
```

**You should see:** A different digest for the same tag `1.0.0`.

**Why it matters:** This is exactly the incident immutable tags prevent.

---

## Exercise 4: Promote by re-tagging the same digest

**Goal:** Move an artifact between stages without rebuilding (Q3, Q6).

**Steps:** Tag the existing image as a release candidate and push that tag.

```bash
docker pull localhost:5000/demo:1.0.0
docker tag localhost:5000/demo:1.0.0 localhost:5000/demo:release-candidate
docker push localhost:5000/demo:release-candidate
curl -s http://localhost:5000/v2/demo/tags/list ; echo
```

**You should see:** Both tags listed, pointing at the same digest from Exercise 3.

**Why it matters:** Promotion changes status, never contents.

---

## Exercise 5: Inspect what is actually inside an image

**Goal:** Check layers and size before blaming the network (Q10).

**Steps:** Look at image history and size.

```bash
docker images localhost:5000/demo
docker history localhost:5000/demo:1.0.0
```

**You should see:** A small image with a short layer list.

**Why it matters:** Bloated layers are the usual cause of slow pulls.

---

## Exercise 6: Simulate a pull-through cache decision

**Goal:** Reason about proxying a public registry (Q2, Q8).

**Steps:** On paper, list what breaks if Docker Hub is down for an hour: fresh CI builds, new nodes, autoscaling. Then note which of those a local proxy cache would save, and what you would monitor on the proxy itself.

**You should see:** A short list where cached base images keep builds and scaling alive.

**Why it matters:** Interviewers want the trade-off, not just the tool name.

---

## Exercise 7: Write a retention rule

**Goal:** Draft cleanup that never deletes the deployed artifact (Q7, Q9).

**Steps:** Write rules for three classes: release tags (keep), dev builds (keep 14 days), untagged images (delete after 1 day). Add one explicit exception: anything currently deployed or needed for rollback.

**You should see:** A policy you could translate into an ECR lifecycle rule or a Nexus cleanup task.

**Why it matters:** Retention mistakes delete rollbacks; good rules cannot.

---

## Exercise 8: Check who can push

**Goal:** Audit push access the way you would in production (Q11).

**Steps:** For a registry you use, list which identities can push, which can only pull, and whether any long-lived password sits in CI variables. Note how OIDC federation would replace it.

**You should see:** At least one improvement, usually a shared long-lived credential.

**Why it matters:** The registry is a supply-chain chokepoint; access is the first control.

---

## Exercise 9: Registry-down tabletop

**Goal:** Answer 'the registry is down, what still works?' (Q12).

**Steps:** Walk through a deploy, a rollback and an autoscale event during a registry outage. Note what a per-cluster pull-through cache or a managed registry changes.

**You should see:** Running pods fine; new pulls, rollouts and scaling blocked without a cache.

**Why it matters:** This is the availability answer senior interviewers probe for.

---

## Clean up

```bash
docker rm -f lab-registry
```
