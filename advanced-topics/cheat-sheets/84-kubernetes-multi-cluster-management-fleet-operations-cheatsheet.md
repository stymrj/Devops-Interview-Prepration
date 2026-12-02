# Kubernetes Multi-Cluster Management & Fleet Operations — Cheat Sheet

## Why more than one cluster

One cluster is simple until the blast radius, the map, or the org chart forces the split. One giant cluster means one control plane outage takes everything; users in other regions need workloads in their region; teams need different upgrade windows and compliance rules. Every extra cluster is its own control plane, upgrades and monitoring — a fleet is overhead until one of those forces it.

## Topologies

| Shape | How it works | When to pick it |
|---|---|---|
| Hub-and-spoke | One management cluster deploys to the rest (ArgoCD / Fleet hub) | Central control, one place to change things |
| Peer clusters | Equals, each deploys itself from the same Git repo | No hub to fail, independence per cluster |
| One big cluster | No fleet at all | Small scale, one region, one team — start here |

A fleet is the management layer that treats many clusters as one thing, whatever the topology. A hub is a single point of failure for deployments — spokes keep running, but nothing new deploys until it's back.

## Version skew

| Rule | Number |
|---|---|
| Kubernetes tolerates (control plane vs kubelet) | 3 minor versions |
| Fleet target | 1–2 declared versions, moving together |
| Canary ahead of the fleet | 1 cluster, never the fleet |

An old cluster left behind becomes the exception that eats your weekends. Publish a version matrix; every cluster is on a supported version or on its way to one.

## Provisioning with Cluster API

A cluster is a Kubernetes object, not a runbook. Cluster API declares the Cluster, the infrastructure provider creates the machines, and the control plane comes up the same way every time.

```yaml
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

ClusterClass is the fleet's contract — machine image, node sizes, networking, add-ons — inherited by every cluster. Any exception to it is a decision, not drift. Managed services (EKS, GKE, AKS) are the alternative: the cloud builds the control plane, you declare the node groups.

## Upgrading the fleet

| Step | What happens |
|---|---|
| Wave 0 — canary | One least-critical cluster, upgrade, watch for a day |
| Wave 1–n | Next batches, one at a time, a day of watching between waves |
| Add-ons | CNI, ingress controller, CSI driver — upgraded with the cluster, not after |

A fleet upgrade is a rollout, not an event. An add-on that doesn't support the new version is the classic day-2 failure.

## Deploying to the whole fleet

One repo, one deployment tool, generators for the differences. ArgoCD ApplicationSets (or Fleet) fan one source out to every cluster with per-cluster values.

```yaml
# ApplicationSet: one Application per production cluster, from the cluster list.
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

## Fleet sync failures

The signature failure is nineteen clusters green and one behind. Usual causes: the hub couldn't reach it (silent sync failure), hand drift on the cluster, or a bad per-cluster value. A fleet is only as deployed as its least-synced cluster — watch per-cluster status, never the average.

## Cross-cluster networking

Clusters don't share a network by default. Cross-cluster calls go through a gateway: east-west gateways with a service mesh (Istio), Submariner tunnels, or the Gateway API's multi-cluster Services. Connectivity without identity is a hole in the firewall — traffic needs mTLS and a name that works everywhere.

## Identity across clusters

| Model | Reality |
|---|---|
| ServiceAccount token | Namespaced to one cluster — means nothing in another |
| Copied secret | Twenty places to leak, twenty places to rotate |
| Federated OIDC / SPIFFE | One issuer trusted by every cluster; one revocation works everywhere |

```bash
kubectl -n checkout create token api --audience platform-identity --duration 3600s
```

## Policy across the fleet

Kyverno or OPA/Gatekeeper runs as an admission controller in each cluster, but the policies come from the fleet repo — a PR, not twenty kubectl applies. A cluster that missed the sync has no admission control. Keep a compliance view: which clusters have which policies, and which are behind. A cluster without the policy isn't non-compliant, it's unprotected.

## Observability at fleet scale

| Layer | Job |
|---|---|
| Local Prometheus per cluster | Fast local alerts — pages you when one cluster's API is down |
| Central store (Thanos / Cortex / Mimir) | Fleet-wide queries — trends, hot clusters, cost by cluster |
| Logs | Collector per cluster, central store, one query spanning all of them |

```bash
# Fleet-wide query at the central store:
#   sum by (cluster) (rate(http_requests_total{job="apiserver"}[5m]))
```

If the central store dies, every cluster still alerts on its own — never one giant Prometheus for the whole fleet.

## Onboarding a new region, in order

Provision from the ClusterClass → register in the hub (labels: region, environment) → ApplicationSet generates apps → east-west gateway + DNS + connectivity test → OIDC trust + admission policies + RBAC → local Prometheus + central scrape + dashboard → canary app serving traffic → failover drill → runbook. A region you can't fail over to is a region you don't have.

## End-to-end, one line

One cluster until forced to split, then a fleet: declared clusters, one standard, one repo deploying everywhere, federated identity, policy from Git, local alerts with central trends — and a new region only counts once the failover drill passes.
