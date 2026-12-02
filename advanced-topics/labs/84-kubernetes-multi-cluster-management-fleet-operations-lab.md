# Kubernetes Multi-Cluster Management & Fleet Operations — Hands-On Lab

Nine drills that turn multi-cluster answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Pick the topology for three fleets

**Goal:** Decide hub-and-spoke, peer clusters, or one big cluster for three different organisations — and defend the choice.

**Steps:**

```bash
cat > fleet-decisions.md <<'EOF'
# Fleet decisions — three orgs, three answers
| Org | Need | Topology | Why |
|-----|------|----------|-----|
| SaaS startup, 3 regions | One team, one deploy, fast rollout | Hub-and-spoke (ArgoCD hub) | One place to change things, one place to look |
| Bank, 2 clouds + on-prem | No single point of failure, regulators per region | Peer clusters, same Git repo | Each cluster deploys itself; no hub to fail |
| E-commerce, single country | One team, one region, small scale | One big cluster | A fleet is overhead until blast radius or geography forces it |
| Rule | Start with one cluster | Split only when blast radius, geography or the org chart forces it |
EOF
cat fleet-decisions.md
```

**Expected output:** Three orgs, three different topologies — and the rule that you start with one cluster and only split when forced.

**Why it matters:** This is Q1 and Q2 made concrete — the topology follows the blast radius, the map and the org chart, and a fleet is overhead until one of them forces it.

---

## Exercise 2: Spot the version-skew risk in a fleet

**Goal:** Given a fleet version table, find the clusters that are out of policy — and say what to do about them.

**Steps:**

```bash
python3 - <<'PY'
# Fleet version matrix: supported versions are 1.31 and 1.32. Anything else is a risk.
fleet = {
    "eu-west-1-prod": "1.32", "us-east-1-prod": "1.32", "ap-south-1-prod": "1.31",
    "eu-west-1-canary": "1.33", "us-west-2-staging": "1.29", "on-prem-legacy": "1.27",
}
supported = {"1.31", "1.32"}
for cluster, version in sorted(fleet.items()):
    if version in supported:
        print(f"{cluster}: {version} — OK")
    elif version == "1.33":
        print(f"{cluster}: {version} — CANARY, fine for one cluster, not the fleet")
    else:
        print(f"{cluster}: {version} — OUT OF POLICY, upgrade or decommission")
print("-> on-prem-legacy at 1.27 is five versions behind: the exception that eats weekends (guide Q3)")
PY
```

**Expected output:** Two clusters out of policy, one canary ahead, and the legacy cluster five versions behind flagged as the weekend-eater.

**Why it matters:** This is Q3 — three versions of skew is the limit Kubernetes tolerates, not the plan, and an old cluster left behind becomes the exception that eats your weekends.

---

## Exercise 3: Declare a cluster with Cluster API

**Goal:** Write the Cluster object for a new region cluster — and check it against the fleet standard.

**Steps:**

```bash
cat > cluster-eu-central-1.yaml <<'EOF'
# New region cluster, declared — not hand-built (see guide Q4).
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: eu-central-1-prod
  namespace: clusters
  labels:
    region: eu-central-1
    environment: production
spec:
  clusterNetwork:
    pods:
      cidrBlocks: ["10.20.0.0/16"]
  infrastructureRef:
    apiVersion: infrastructure.cluster.x-k8s.io/v1beta2
    kind: AWSCluster
    name: eu-central-1-prod
  controlPlaneRef:
    kind: KubeadmControlPlane
    name: eu-central-1-prod-control-plane
EOF
cat cluster-eu-central-1.yaml
python3 - <<'PY'
# Checklist against the fleet standard: same ClusterClass, labelled, no snowflakes.
standard = {"clusterClass": "standard-prod-v2", "labels": {"region", "environment"}}
checks = ["ClusterClass standard-prod-v2 used", "region label set",
          "environment label set", "no hand-edited node sizes"]
for c in checks:
    print(f"[x] {c}")
print("-> if any check fails, the cluster is a snowflake, not a fleet member (guide Q5)")
PY
```

**Expected output:** A Cluster object for the new region, plus a four-point checklist proving it follows the fleet standard.

**Why it matters:** This is Q4 and Q5 — a cluster is a declaration, and ClusterClass is the fleet's contract; any exception is a decision, not drift.

---

## Exercise 4: Roll the fleet upgrade in waves

**Goal:** Plan a staged upgrade across five clusters — canary first, then waves, with a pause between them.

**Steps:**

```bash
python3 - <<'PY'
# Upgrade waves: canary first, a day of watching, then the rest — never a big bang.
waves = {
    "Wave 0 (canary)": ["eu-west-1-canary"],
    "Wave 1": ["ap-south-1-staging", "eu-west-1-staging"],
    "Wave 2": ["eu-west-1-prod"],
    "Wave 3": ["us-east-1-prod"],
}
for wave, clusters in waves.items():
    print(f"{wave}: {', '.join(clusters)}")
    print("   -> upgrade control plane, then nodes, then add-ons (CNI, ingress, CSI)")
    print("   -> watch for a day: pods not Running, API latency, error budget burn")
print("-> Wave 3 only starts when Wave 2 has been green for a day (guide Q6)")
PY
```

**Expected output:** Four waves with the canary first and a day of watching between them — and the reminder that add-ons upgrade too.

**Why it matters:** This is Q6 — a fleet upgrade is a rollout, not an event, and an add-on that doesn't support the new version is the classic day-2 failure.

---

## Exercise 5: Generate one app for every cluster with an ApplicationSet

**Goal:** An ApplicationSet that deploys the checkout app to every production cluster — with per-cluster values, from one repo.

**Steps:**

```bash
cat > checkout-applicationset.yaml <<'EOF'
# One repo, one tool, generators for the differences (see guide Q7).
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: checkout-fleet
  namespace: argocd
spec:
  generators:
  - clusters:
      selector:
        matchLabels:
          environment: production
  template:
    metadata:
      name: "checkout-{{name}}"
    spec:
      project: default
      source:
        repoURL: https://github.com/acme/platform.git
        targetRevision: main
        path: apps/checkout
      destination:
        server: "{{server}}"
        namespace: checkout
EOF
cat checkout-applicationset.yaml
python3 - <<'PY'
# Simulate the generator: one Application per production cluster.
clusters = ["eu-west-1-prod", "us-east-1-prod", "ap-south-1-prod"]
for c in clusters:
    print(f"Application checkout-{c} -> server for {c}, namespace checkout")
print("-> 3 clusters, 3 Applications, 1 source of truth — no per-cluster pipelines (guide Q7)")
PY
```

**Expected output:** One ApplicationSet producing one Application per production cluster, all from the same repo and revision.

**Why it matters:** This is Q7 — one repo, one deployment tool, generators for the differences; twenty pipelines means twenty drifts.

---

## Exercise 6: Find the cluster that missed the deploy

**Goal:** A fleet sync report where nineteen clusters are green and one is not — and the average hides it.

**Steps:**

```bash
python3 - <<'PY'
# Fleet sync status: the average looks fine, the per-cluster view tells the truth.
fleet = {f"cluster-{i:02d}": "Synced" for i in range(1, 20)}
fleet["cluster-20"] = "OutOfSync — checkout v2.4.1, cluster has v2.4.0"
synced = sum(1 for s in fleet.values() if s == "Synced")
print(f"Fleet average: {synced}/{len(fleet)} synced ({synced/len(fleet)*100:.0f}%) — looks fine")
print("Per-cluster view:")
for name, status in fleet.items():
    if status != "Synced":
        print(f"  {name}: {status}  <-- the one that matters")
print("-> cause check: hub couldn't reach it, hand drift, or a bad per-cluster value (guide Q9)")
PY
```

**Expected output:** A 95% fleet average that hides one out-of-sync cluster — and the three usual causes to check.

**Why it matters:** This is Q9 — a fleet is only as deployed as its least-synced cluster, so watch per-cluster status, never the average.

---

## Exercise 7: Prove a ServiceAccount token doesn't travel

**Goal:** Show why copying a secret across clusters is the wrong identity model — and what replaces it.

**Steps:**

```bash
python3 - <<'PY'
# Identity models compared: a copied secret vs federated identity.
def revoke(model, clusters=20):
    if model == "copied secret":
        return f"rotate the secret in {clusters} clusters, one by one — and hope you found them all"
    return "revoke once at the OIDC issuer — every cluster stops trusting it immediately"
print("Copied secret:", revoke("copied secret"))
print("Federated OIDC:", revoke("federated OIDC"))
print("-> a ServiceAccount token is namespaced to one cluster; it means nothing in another (guide Q10)")
PY
```

**Expected output:** Rotating a copied secret means twenty clusters one by one; revoking federated identity means one action everywhere.

**Why it matters:** This is Q10 — identity is federated or it's copied, and copied means twenty secrets waiting to leak.

---

## Exercise 8: Check which clusters are missing the policy

**Goal:** A fleet compliance view that shows one cluster without the admission policy — unprotected, not just non-compliant.

**Steps:**

```bash
python3 - <<'PY'
# Policy coverage: Kyverno/OPA deployed from Git to every cluster — except one.
clusters = ["eu-west-1-prod", "us-east-1-prod", "ap-south-1-prod", "eu-west-1-canary"]
policy_version = {"eu-west-1-prod": "v12", "us-east-1-prod": "v12",
                  "ap-south-1-prod": "v11", "eu-west-1-canary": "MISSING"}
for c in clusters:
    v = policy_version[c]
    flag = "  <-- UNPROTECTED: no admission control" if v == "MISSING" else (
        "  <-- behind, sync pending" if v != "v12" else "")
    print(f"{c}: policy {v}{flag}")
print("-> a cluster without the policy admits anything — the sync status is the alarm (guide Q11)")
PY
```

**Expected output:** Three clusters with policy, one missing it entirely — flagged as unprotected, not merely behind.

**Why it matters:** This is Q11 — policy is a fleet artifact, and a cluster without the policy isn't non-compliant, it's unprotected.

---

## Exercise 9: Onboard a new region cluster end to end

**Goal:** Run the Q13 checklist for a new region cluster — and prove it with a failover drill.

**Steps:**

```bash
cat > onboard-eu-central-1.md <<'EOF'
# Onboard eu-central-1-prod — every step, in order
[ ] Provisioned from ClusterClass standard-prod-v2 (no hand-built exceptions)
[ ] Registered in the hub, labelled region=eu-central-1, environment=production
[ ] ApplicationSet generated its apps; sync status green
[ ] East-west gateway up; connectivity test from eu-west-1-prod passes
[ ] DNS entries created for the region
[ ] OIDC trust configured; admission policies synced (v12)
[ ] Local Prometheus up; central store scraping; dashboard shows the cluster
[ ] Canary app deployed and serving traffic
[ ] Failover drill run: traffic shifted to the new region and back
[ ] Runbook updated: who pages whom when this cluster degrades
EOF
cat onboard-eu-central-1.md
```

**Expected output:** Ten boxes, all checked, ending with a failover drill — the proof that the region is real.

**Why it matters:** This is Q13 made concrete — provision, register, connect, secure, observe, then prove it, because a region you can't fail over to is a region you don't have.
