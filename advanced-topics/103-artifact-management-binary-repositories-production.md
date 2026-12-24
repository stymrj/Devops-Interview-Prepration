# Artifact Management & Binary Repositories in Production Interview Preparation Guide

*How to Answer Artifact Management Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why artifacts need a home of their own
2. Versioning, promotion and immutability
3. Proxying, retention and cost
4. Security, availability and incident stories

---

## Why artifacts need a home of their own

### Q1: What is an artifact repository, and why not just build on the server?

**How to Answer:**

"An artifact repository is the single place where built outputs live — container images, JARs, npm packages, Helm charts, binaries. Tools like Nexus, JFrog Artifactory, ECR or GitHub Packages do this job. Building on the server means every environment quietly runs something slightly different, and nobody can say exactly what is in production. With a repository, I build once, store that exact artifact, and every environment pulls the identical bytes."

**Key Point:** "Build once, store it once, deploy the same bytes everywhere."

---

### Q2: What is the difference between a hosted, proxy and virtual repository?

**How to Answer:**

"A hosted repository stores artifacts my own pipelines publish, like our internal images. A proxy repository sits in front of a public registry such as Docker Hub or Maven Central and caches what we pull, so builds stay fast and keep working if the upstream has a bad day. A virtual repository groups several of these behind one URL, so developers configure one endpoint instead of five. In Nexus and Artifactory all three types are first-class, and most real setups use a mix."

**Key Point:** "Hosted is ours, proxy caches theirs, virtual is one front door for both."

---

### Q3: Why does 'build once, promote everywhere' matter so much?

**How to Answer:**

"If staging and production run different builds, then staging tested something production never ran. A rebuild can pick up a newer base image or a patched dependency, and now my test evidence means nothing. So the pipeline builds one artifact, tags it, and promotion just moves that same artifact through environments with approvals in between. When something breaks, I know the exact artifact that passed staging is the one that failed in prod, which makes debugging honest."

**Key Point:** "Promotion moves the tested artifact — it never rebuilds it."

---

## Versioning, promotion and immutability

### Q4: How do you version artifacts so they stay traceable?

**How to Answer:**

"I tag with something immutable and traceable, usually the Git commit SHA, sometimes alongside a semantic version for releases. A tag like `latest` is fine for humans browsing, but a deployment should pin the exact digest or version it was tested with. I also attach metadata — who built it, from which commit, which pipeline run — so any artifact in production can be traced back to source in seconds. If I cannot answer 'what commit is this?', the versioning scheme is broken."

```bash
docker build -t registry.example.com/payments:$(git rev-parse --short HEAD) .
docker push registry.example.com/payments:$(git rev-parse --short HEAD)
```

**Key Point:** "Every artifact should answer: which commit, which build, who pushed it."

---

### Q5: Why should artifacts be immutable once published?

**How to Answer:**

"If someone can overwrite version 1.4.2 after it was tested, then version 1.4.2 means nothing — two servers can run different code under the same name. Immutability means a published version can never change; a fix is a new version, full stop. Most registries let me enforce this, for example ECR immutable tags or Artifactory preventing redeploy of release versions. It also protects rollbacks, because the old artifact I roll back to is guaranteed to be the old artifact."

**Key Point:** "A version that can change is not a version, it is a rumour."

---

### Q6: How do promotion gates work between environments?

**How to Answer:**

"Promotion is usually a metadata change, not a copy — the artifact gets marked as approved for staging, then for production, or it moves between repositories like `dev`, `staging` and `release`. Gates sit between those steps: tests passed, image scan clean, maybe a manual approval for prod. The important part is the artifact itself never changes during promotion, only its status. That gives me an audit trail of exactly which artifact was approved, by whom, and when."

**Key Point:** "Gates change an artifact's status, never its contents."

---

### Q7: Snapshot versus release versions — what is the difference?

**How to Answer:**

"In the Maven world, a SNAPSHOT version is a moving target that can be overwritten during development, while a release version is frozen forever. The same idea exists everywhere: dev builds are disposable and frequent, release builds are permanent and rare. I keep them in separate repositories with different rules — snapshots get aggressive cleanup, releases get immutability and long retention. Mixing them in one repo with one policy is how storage bills and confusion both grow."

**Key Point:** "Snapshots are disposable, releases are forever — store them that way."

---

## Proxying, retention and cost

### Q8: Why proxy public registries instead of pulling directly?

**How to Answer:**

"Three reasons: speed, availability and control. A local cache makes builds faster and survives Docker Hub rate limits or an upstream outage. It also gives me one place to scan and approve what enters the company, instead of every laptop pulling random images directly. And when a public package is yanked or compromised, my cached, approved copy keeps production builds working while we decide what to do. The trade-off is I now operate that proxy, so it needs monitoring like any production service."

**Key Point:** "A proxy turns an external dependency into a controlled, cached one."

---

### Q9: How do you stop the repository growing forever?

**How to Answer:**

"With retention policies, because developers will push an image for every commit and never delete anything. I keep release artifacts long-term, keep recent dev builds for a few weeks, and delete untagged or superseded images automatically — ECR lifecycle policies or Nexus cleanup tasks do this well. The rule I protect is simple: never delete anything currently deployed or needed for a rollback. Storage is cheap compared to an outage, but thousands of stale images still cost real money and slow down listing and scanning."

```json
{
  "rules": [{
    "rulePriority": 1,
    "description": "Keep last 30 tagged images",
    "selection": {"tagStatus": "tagged", "tagPrefixList": ["v"],
                  "countType": "imageCountMoreThan", "countNumber": 30},
    "action": {"type": "expire"}
  }]
}
```

**Key Point:** "Retention deletes the disposable, never the deployed or the rollback."

---

### Q10: How do you handle a huge artifact or a slow pull during deployment?

**How to Answer:**

"First I check whether the artifact itself is bloated — a 2 GB image usually means build tools or caches leaked into the final layer, and multi-stage builds fix that. Then I look at locality: pulling from a registry in the same cloud region, or a pull-through cache near the cluster, is dramatically faster than crossing the internet. Layer caching helps too, because only changed layers travel. If nodes still spend minutes pulling, that shows up as slow rollouts and slow autoscaling, so I treat image size as a deployment-speed problem, not just storage."

**Key Point:** "Small images and a nearby registry make rollouts and scaling fast."

---

## Security, availability and incident stories

### Q11: How do you secure an artifact repository?

**How to Answer:**

"I start with identity: pipelines push with short-lived credentials like OIDC federation, not long-lived passwords sitting in CI variables. Then least privilege — a service can push only its own repository and pull only what it needs. On top of that come scanning on push, blocking promotion of artifacts with critical vulnerabilities, and signing so deploys can verify the artifact came from our pipeline. The repository is a supply-chain chokepoint, so I protect it like production, because it basically is."

**Key Point:** "Short-lived push credentials, least privilege, scan and sign before promotion."

---

### Q12: What happens when the artifact repository goes down?

**How to Answer:**

"Running workloads usually keep running, because they already pulled their images — the pain hits new deployments, rollouts and autoscaling, which suddenly cannot pull. That is why I treat the registry as tier-one infrastructure: managed services like ECR where possible, or a highly available setup with backups if we self-host Nexus or Artifactory. A pull-through cache in each cluster also buys time. And I rehearse the question 'can we still deploy during a registry outage?' before an incident asks it for real."

**Key Point:** "A registry outage freezes deploys and scaling — run it like tier-one."

---

### Q13: Tell me about an artifact-related incident and how you fixed it.

**How to Answer:**

"A classic one is a mutable tag being overwritten — someone pushed a new image as `v1.4.2`, half the fleet pulled the old one, half pulled the new one, and the bug report made no sense. The fix is boring and permanent: immutable tags, deployments pinned by digest, and promotion by metadata instead of re-tagging. Another common one is a cleanup policy deleting an image that a rollback needed, which is why retention must exclude deployed artifacts. Both stories end the same way: the repository rules should make the mistake impossible, not just discouraged."

```bash
# Deploy by digest, not by a tag someone can move
kubectl set image deployment/payments \
  payments=registry.example.com/payments@sha256:<digest>
```

**Key Point:** "Make the mistake impossible with immutability and digest pinning."
