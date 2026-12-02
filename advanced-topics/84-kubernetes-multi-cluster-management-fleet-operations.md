# Kubernetes Multi-Cluster Management & Fleet Operations Interview Preparation Guide

*How to Answer Kubernetes Multi-Cluster Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Why More Than One Cluster](#why-more-than-one-cluster)
2. [Topologies & Provisioning the Fleet](#topologies--provisioning-the-fleet)
3. [Deploying & Networking Across Clusters](#deploying--networking-across-clusters)
4. [Identity, Policy & Observability at Fleet Scale](#identity-policy--observability-at-fleet-scale)
5. [Multi-Cluster in Production](#multi-cluster-in-production)

---

## Why More Than One Cluster

### Q1: Why run multiple clusters instead of one big one?

**How to Answer:**

"I'd say the honest answer is that one cluster stops being enough for three reasons, and they usually arrive together. First, blast radius: a bad etcd or a control-plane outage in one giant cluster takes everything down, while a fleet loses one cluster and the rest keep serving. Second, geography: users in Europe need their workloads in Europe, and one cluster can't be in two regions at once. Third, independence: different teams need different upgrade windows, different compliance rules, and sometimes different clouds. The cost is real though — every cluster is its own control plane, its own upgrades, its own monitoring. My line: one cluster is simple until the blast radius, the map, or the org chart forces the split — then the job becomes managing the fleet, not the cluster."

**Key Point:** "One cluster is simple until blast radius, geography, or the org chart forces the split — then the job is managing the fleet, not the cluster."

---

### Q2: What's the difference between a fleet, a hub-and-spoke setup, and peer clusters?

**How to Answer:**

"I'd draw three shapes, because the interviewer wants to see which one you'd pick and why. Hub-and-spoke has one management cluster that deploys to the rest — the hub holds ArgoCD or Fleet, the spokes just run workloads. It's the most common: one place to look, one place to change things. Peer clusters are equals — each one deploys itself, usually from the same Git repo, and there's no hub to fail. That's simpler to reason about but harder to change in one go. And a fleet is really just the name for the whole set — the management layer that treats many clusters as one thing, whatever the topology. The trap is picking a hub and forgetting it's a single point of failure: if the hub goes down, the spokes keep running, but nothing new deploys until it's back. My line: hub-and-spoke for central control, peers for independence, and a fleet is the layer that makes either of them manageable."

**Key Point:** "Hub-and-spoke gives central control, peers give independence — and a fleet is the management layer that makes either shape workable."

---

### Q3: How do you keep version skew from turning into a support nightmare?

**How to Answer:**

"I'd say the rule is simple and the discipline is the hard part: the fleet runs a small set of known versions, and every cluster is either on one of them or on its way to one. Kubernetes supports a skew of three minor versions between the control plane and the kubelets, but that's a compatibility floor, not a target — running five versions in production means five different bugs and five different behaviours. The practical fix is a version matrix: the platform publishes the supported versions, each cluster declares its target, and the rollout moves one cluster at a time. The trap is letting one team pin an old version forever because their app can't upgrade — that cluster becomes the exception that eats your weekends. My line: three versions of skew is the limit Kubernetes tolerates, not the plan — the plan is one or two versions, declared, and moving together."

**Key Point:** "Kubernetes tolerates three versions of skew, but the plan is one or two declared versions moving together — an old cluster left behind becomes the exception that eats your weekends."

---

## Topologies & Provisioning the Fleet

### Q4: How do you create a new cluster without doing it by hand?

**How to Answer:**

"I'd say with Cluster API, because a cluster should be a Kubernetes object like anything else. You declare a Cluster resource, the infrastructure provider — AWS, Azure, GCP — creates the machines, and the control plane comes up the same way every time. The power is in ClusterClass: one template that says 'this is what a standard cluster looks like', and every new cluster is an instance of it. The alternative is the managed route — EKS, GKE, AKS — where the cloud builds the control plane for you and you just declare the node groups. The trap is hand-building clusters from runbooks: the third one is already different from the first, and nobody can say why. My line: a cluster is a declaration, not a runbook — Cluster API or a managed service, but never a person clicking through a console."

```yaml
# Cluster API: a new cluster is a declarative object, not a runbook.
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: eu-west-1-prod
  namespace: clusters
spec:
  clusterNetwork:
    pods:
      cidrBlocks: ["10.10.0.0/16"]
  infrastructureRef:
    apiVersion: infrastructure.cluster.x-k8s.io/v1beta2
    kind: AWSCluster
    name: eu-west-1-prod
  controlPlaneRef:
    kind: KubeadmControlPlane
    name: eu-west-1-prod-control-plane
```

**Key Point:** "A cluster is a declaration, not a runbook — Cluster API or a managed service, never a person clicking through a console."

---

### Q5: What does ClusterClass buy you that a plain Cluster object doesn't?

**How to Answer:**

"I'd say ClusterClass is the difference between a fleet and a pile of clusters. A plain Cluster object describes one cluster; a ClusterClass describes the standard — the machine image, the node sizes, the networking, the add-ons — and every cluster built from it inherits that standard. When the standard changes — a new CNI version, a new node image — you update the class and roll the change out, instead of editing fifty clusters by hand. The trap is letting teams fork the template: the moment one cluster has a special snowflake config, the fleet standard is a lie and upgrades stop being uniform. My line: ClusterClass is the fleet's contract — one standard, inherited by every cluster, and any exception to it is a decision, not a drift."

**Key Point:** "ClusterClass is the fleet's contract — one standard inherited by every cluster, and any exception to it is a decision, not drift."

---

### Q6: How do you upgrade a whole fleet without a big bang?

**How to Answer:**

"I'd say in stages, and the canary cluster is the whole technique. You pick one cluster — the least critical, or the one with the most representative workloads — upgrade it first, watch it for a day, and only then roll the next batch. With Cluster API that's a rolling update on the MachineDeployments; with a managed service it's the same idea through the cloud's upgrade path. The key is the pause between waves: if a version breaks something, you want to find out on one cluster, not on all twenty at once. And upgrades mean the add-ons too — the CNI, the ingress controller, the CSI driver — because an add-on that doesn't support the new version is the classic day-2 failure. My line: one canary cluster, a day of watching, then the next wave — a fleet upgrade is a rollout, not an event."

```bash
# Fleet upgrade, staged: canary first, then the rest — one wave at a time.
kubectl get clusters -A --sort-by=.metadata.creationTimestamp
# Upgrade the canary cluster's control plane and nodes, then watch:
kubectl get nodes -l cluster.x-k8s.io/cluster-name=eu-west-1-canary
kubectl get pods -A --field-selector=status.phase!=Running
# Only when the canary is green for a day: roll the next wave.
```

**Key Point:** "A fleet upgrade is a rollout, not an event — one canary cluster, a day of watching, then the next wave, add-ons included."

---

## Deploying & Networking Across Clusters

### Q7: How do you deploy the same app to twenty clusters?

**How to Answer:**

"I'd say from one Git repo, with a tool that fans the change out — ArgoCD ApplicationSets or Fleet are the usual answers. The pattern is hub-and-spoke: the management cluster watches the repo, and for each target cluster it renders the same manifests with per-cluster values — different replica counts, different region, same image. ApplicationSets do it with generators: a Git generator for the list of clusters, a matrix generator for the per-environment overrides. The trap is deploying from twenty pipelines, one per cluster — the moment the pipelines drift, the clusters drift, and nobody can say which version is where. My line: one repo, one deployment tool, generators for the differences — if you can't see the whole fleet's version from one place, you're not deploying to a fleet, you're babysitting twenty clusters."

```yaml
# ArgoCD ApplicationSet: one Application per cluster, generated from the cluster list.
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
```

**Key Point:** "One repo, one deployment tool, generators for the differences — if you can't see the whole fleet's version from one place, you're babysitting twenty clusters."

---

### Q8: How do services in different clusters talk to each other?

**How to Answer:**

"I'd say through a gateway, not through the flat network — because clusters don't share a network by default, and pretending they do is how you get a debugging nightmare. The common patterns are east-west gateways with a service mesh like Istio, which lets a Service in one cluster call a Service in another by the same name, or a tool like Submariner that connects the pod networks with tunnels. The Gateway API now has a standard shape for this too — multi-cluster Services that resolve across clusters. The trap is opening the firewalls and calling it done: cross-cluster traffic needs identity, encryption and observability, not just connectivity. My line: cross-cluster calls go through a gateway with mTLS and a name that works everywhere — connectivity without identity is just a hole in the firewall."

**Key Point:** "Cross-cluster calls go through a gateway with mTLS and a name that works everywhere — connectivity without identity is just a hole in the firewall."

---

### Q9: What goes wrong when a deployment lands on nineteen clusters but not the twentieth?

**How to Answer:**

"I'd say this is the fleet's signature failure, and it's almost always one of three things. First, the cluster was unreachable when the sync ran — the hub couldn't reach it, the sync failed silently, and nobody noticed because the other nineteen went green. Second, the cluster drifted — someone changed something by hand, so the generated manifest no longer applies cleanly. Third, the per-cluster values were wrong — a bad override for that one region, a secret that doesn't exist there. The fix is the same in all three: the fleet needs a per-cluster sync status that screams when one cluster is out of sync, not an average that hides it. My line: a fleet is only as deployed as its least-synced cluster — so watch per-cluster status, never the average, and treat a silent sync failure as an incident."

**Key Point:** "A fleet is only as deployed as its least-synced cluster — watch per-cluster status, never the average, and treat a silent sync failure as an incident."

---

## Identity, Policy & Observability at Fleet Scale

### Q10: How does identity work when a workload lives on many clusters?

**How to Answer:**

"I'd say the hard truth first: a ServiceAccount doesn't travel — it's a namespaced object in one cluster, and the token it issues means nothing in another. The real answer is federated identity: each cluster trusts the same OIDC provider, so a workload's identity is proven the same way everywhere, and workload identity systems like SPIFFE give every pod an identity that other clusters can verify. The trap is copying the same long-lived secret into twenty clusters — that's twenty places to leak, twenty places to rotate, and no way to revoke one without touching them all. My line: identity is federated or it's copied — federated means one revocation works everywhere, copied means twenty secrets waiting to leak."

```bash
# One identity, verified everywhere: check what a pod's token proves.
kubectl -n checkout create token api --audience platform-identity --duration 3600s
# The same OIDC issuer is trusted by every cluster in the fleet, so this
# identity is provable on any cluster — no per-cluster secret to copy.
kubectl get --raw /.well-known/openid-configuration | head -5
```

**Key Point:** "Identity is federated or it's copied — federated means one revocation works everywhere, copied means twenty secrets waiting to leak."

---

### Q11: How do you enforce the same policy on every cluster?

**How to Answer:**

"I'd say policy has to be deployed like an app — from the same repo, to every cluster, with the same sync status. Kyverno or OPA/Gatekeeper runs as an admission controller in each cluster, but the policies themselves come from the fleet repo, so adding a rule means a PR, not twenty kubectl applies. The trap is thinking the policy is enforced because it's written down somewhere — a cluster that missed the sync has no admission control, and the workloads it admits are the ones that break the rule. So the fleet needs a compliance view: which clusters have which policies, and which ones are behind. My line: policy is a fleet artifact, not a cluster artifact — deployed from Git to every cluster, and a cluster without the policy isn't non-compliant, it's unprotected."

**Key Point:** "Policy is a fleet artifact, not a cluster artifact — deployed from Git to every cluster, and a cluster without the policy isn't non-compliant, it's unprotected."

---

### Q12: How do you observe twenty clusters as one system?

**How to Answer:**

"I'd say with a two-layer setup: each cluster keeps its own Prometheus for fast local alerts, and a central store — Thanos, Cortex or Mimir — pulls the metrics up for fleet-wide queries. The local layer is what pages you at 3am when one cluster's API is down; the central layer is what shows you the fleet trend — which clusters are hot, which version is misbehaving, where the cost is going. Logs follow the same shape: a collector per cluster, a central store, and one query that can span all of them. The trap is building one giant Prometheus for the whole fleet — it becomes the single point of failure that takes observability down with it. My line: local for paging, central for trends — and if the central store dies, every cluster still alerts on its own."

```bash
# Fleet view: one query across all clusters, from the central store.
# Thanos Querier (or Mimir) aggregates every cluster's Prometheus:
#   sum by (cluster) (rate(http_requests_total{job="apiserver"}[5m]))
# Local check, per cluster, still works when the centre is down:
kubectl -n monitoring get pods -l app=prometheus
```

**Key Point:** "Local Prometheus for paging, central store for trends — and if the centre dies, every cluster still alerts on its own."

---

## Multi-Cluster in Production

### Q13: Walk me through adding a new region cluster to a live fleet.

**How to Answer:**

"I'd run it as a checklist, because a half-onboarded cluster is worse than no cluster. First, provision it from the ClusterClass — same standard, no hand-built exceptions. Then join it to the fleet: register it in the hub, label it with region and environment, and let the ApplicationSet generate its apps. Then the networking: the east-west gateway, the DNS entries, and a connectivity test from an existing cluster. Then identity and policy: the OIDC trust, the admission policies, the RBAC that lets the platform manage it. Then observability: the local Prometheus, the central scrape, and a dashboard that shows it. And finally the proof: deploy the canary app, watch the sync status go green, and run a failover drill — because a region cluster that has never failed over is a region cluster you can't trust. My line: provision from the standard, register, connect, secure, observe, then prove it — a region you can't fail over to is a region you don't have."

**Key Point:** "Provision from the standard, register, connect, secure, observe, then prove it — a region you can't fail over to is a region you don't have."
