# Kubernetes Multi-Tenancy & Resource Governance — Cheat Sheet

## Why share a cluster

One cluster per team is simple and wasteful — a control plane, upgrades and monitoring per team, most of them half-empty. One shared cluster pools spare capacity, but only if the governance is real. The four risks: resource theft, cross-tenant visibility, a shared apiserver, and a shared kernel.

## Pick the tenancy model

| Need | Model |
|---|---|
| Separate names, quotas, permissions | Namespace |
| Own CRDs, own apiserver view | Virtual cluster (vCluster, Capsule) |
| Regulated data, own upgrade schedule, isolated blast radius | Separate cluster |

Start with namespaces; move up only when the need forces it.

## Requests, limits, LimitRange

| Mechanism | What it does |
|---|---|
| Request | Reservation the scheduler uses — a pod with no request is placed for free |
| Limit | Ceiling the kubelet enforces — CPU throttled, memory OOM-killed past it |
| LimitRange | Default request/limit per namespace, so forgotten pods still get fenced |

```yaml
# LimitRange: every pod in the tenant namespace gets defaults.
apiVersion: v1
kind: LimitRange
metadata:
  name: tenant-defaults
  namespace: team-checkout
spec:
  limits:
  - default:
      cpu: 500m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    type: Container
```

## ResourceQuota

Caps the totals per namespace: CPU/memory requested, pods, Services, PVCs. It's a budget on requests, not a fence on behaviour — it doesn't cap actual usage, API calls, disk or network.

```bash
kubectl create quota team-checkout-quota --hard=requests.cpu=10,requests.memory=20Gi,pods=20 -n team-checkout
kubectl describe quota team-checkout-quota -n team-checkout
```

## PriorityClasses & preemption

| Tier | Value | Behaviour |
|---|---|---|
| Platform / system-critical | Highest | Never preempted |
| Tenant production | 10000 | Can preempt batch, never the platform |
| Tenant batch / best-effort | 1000 | Preemptible by production |

Priority decides who gets the last seat, preemption takes a seat back. If everything is high priority, nothing can preempt anything — and preemption without a PDB can take a service down.

## NetworkPolicy

Kubernetes networking is flat by default — a pod in namespace A can reach a Service in namespace B. Fix it with default-deny first, then explicit allows.

| Rule | Effect |
|---|---|
| Default-deny (all pods, ingress + egress) | Nothing flows unless allowed |
| Allow same-namespace | Tenants talk to themselves |
| Allow DNS + monitoring | Platform services still reachable |

Policies are enforced by the CNI — check the CNI supports them before promising isolation.

## RBAC per tenant

| Do | Don't |
|---|---|
| Namespace-scoped Role per tenant | ClusterRoleBinding for a tenant group |
| RoleBinding per namespace | Broad read access across namespaces |
| Audit log alerts on cross-namespace access | Trust the default service account |

A ClusterRole is fine as a template — but it must be bound per-namespace, or it applies cluster-wide.

## Node fencing

| Mechanism | Strength |
|---|---|
| Taint + toleration | Hard fence — pods without the toleration can't schedule there |
| Node affinity | Soft wish — the scheduler can ignore it when busy |
| Dedicated node pool | Isolation, at the cost of utilisation when the tenant is quiet |

Taint the platform's own nodes too, so tenant pods never land next to control-plane components.

## Cost attribution

Label every namespace with its tenant, then split the bill per namespace (Kubecost / OpenCost). Charge on requests with usage shown alongside — charging on limits bills tenants for capacity they never touched. A tenant that requests 0.5 CPU and uses 4 is getting a free ride: fix the requests before arguing about the bill.

## The shared control plane

Quotas don't cover the apiserver. One tenant's runaway controller can flood it and slow every tenant; etcd watch load grows the same way. Defences: API priority and fairness to cap per-user rates, audit logs to find the noisy tenant, admission policies rejecting absurd objects — and the platform's own components on the highest priority class.

## Self-service without cluster-admin

Never wider RBAC — a layer above it. A Git PR per tenant provisions the namespace, quota, RoleBinding and NetworkPolicy; ArgoCD applies it after policy checks. Tenants needing control-plane freedom get a virtual cluster. A tenant that needs cluster-admin needs its own cluster.

## Onboarding, in order

Namespace (labelled) → LimitRange defaults → ResourceQuota → PriorityClass tier → Role + RoleBinding → NetworkPolicy (default-deny + allows) → node placement → dashboards, alerts, cost view → runbook (who pages whom on preemption). Every time, no shortcuts.

## End-to-end, one line

Namespace, defaults, quota, RBAC, network policy, nodes, observability — in that order, every time — because a missed step becomes an incident.
