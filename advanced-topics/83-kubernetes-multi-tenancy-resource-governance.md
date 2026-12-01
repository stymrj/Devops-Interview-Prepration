# Kubernetes Multi-Tenancy & Resource Governance Interview Preparation Guide

*How to Answer Kubernetes Multi-Tenancy Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Multi-Tenancy Fundamentals](#multi-tenancy-fundamentals)
2. [Fair Sharing: CPU, Memory & Scheduling](#fair-sharing-cpu-memory--scheduling)
3. [Isolation: Network, Identity & Nodes](#isolation-network-identity--nodes)
4. [Cost, Self-Service & Day-2](#cost-self-service--day-2)
5. [Multi-Tenancy in Production](#multi-tenancy-in-production)

---

## Multi-Tenancy Fundamentals

### Q1: What is multi-tenancy, and why not just give every team its own cluster?

**How to Answer:**

"I'd say multi-tenancy is several teams sharing one cluster, each fenced off so they can't hurt each other — their own namespaces, their own quotas, their own permissions. The reason not to give every team a cluster is cost and toil: every cluster means its own control plane, its own upgrades, its own monitoring, and most teams use a fraction of what they asked for. Sharing one cluster pools the spare capacity, so a quiet team at night funds a busy team's deploy. The trade-off is real though — one bad tenant can take the whole cluster down if the fences are weak. My line: one cluster per team is simple and wasteful; one shared cluster is cheap and powerful — but only if the governance is real, not a hope."

**Key Point:** "Multi-tenancy is teams sharing one cluster behind real fences — cheaper and better utilised than a cluster per team, but only as safe as the governance around it."

---

### Q2: Namespace, virtual cluster, or separate cluster — how do you choose?

**How to Answer:**

"I'd start from how much trust and isolation the tenants actually need. Namespaces are the default: cheap, native, and enough when teams trust each other and just need separate names, quotas and permissions. Virtual clusters — vCluster, Capsule — give each tenant their own control plane API on top of the shared one, so they can install their own CRDs and feel like they own a cluster without paying for one. Separate clusters are for the hard cases: regulated data, a tenant that needs its own upgrade schedule, or a blast radius you can't share. The interview trap is picking the heaviest option first — I'd say start with namespaces, move to virtual clusters when tenants need control-plane freedom, and split clusters only when compliance or blast radius forces it. My line: namespaces by default, virtual clusters for control-plane freedom, separate clusters only when the risk demands it."

**Key Point:** "Namespaces by default, virtual clusters when tenants need their own control-plane freedom, separate clusters only when compliance or blast radius forces the split."

---

### Q3: What actually makes tenants unsafe to share a cluster?

**How to Answer:**

"I'd name three risks, because interviewers want the failure modes, not the definition. First, resource theft: one tenant's runaway job eats all the CPU and starves everyone else. Second, visibility: by default a pod in one namespace can talk to a Service in another, and a user with broad read access can list other tenants' secrets. Third, the shared control plane: one tenant hammering the API with a bad controller can slow the apiserver for every tenant. And the quiet one people miss is the node itself — a tenant that escapes a container lands on a host shared with everyone. My line: the risks are resource theft, cross-tenant visibility, a shared apiserver, and a shared kernel — the fences have to cover all four, not just one."

**Key Point:** "The four shared-cluster risks are resource theft, cross-tenant visibility, a shared apiserver, and a shared kernel — the fences have to cover all of them."

---

## Fair Sharing: CPU, Memory & Scheduling

### Q4: How do you stop one tenant hogging all the CPU and memory?

**How to Answer:**

"I'd say requests and limits are the whole mechanism — and the defaults are what makes them actually work. A request is the reservation the scheduler uses, so a pod with no request is a pod the scheduler places for free, and that's how one tenant silently eats the cluster. A limit is the ceiling the kubelet enforces: cross the CPU limit and you're throttled, cross the memory limit and you're OOM-killed. The trick is the LimitRange: it sets a default request and limit per namespace, so a tenant that forgets to set one still gets fenced in. But limits alone aren't fair sharing — without a quota a tenant can just run a hundred small pods. My line: requests reserve, limits cap, LimitRange makes both automatic — and a quota is what stops a tenant gaming it with volume."

```yaml
# LimitRange: every pod in the tenant namespace gets a default request/limit.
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

**Key Point:** "Requests reserve, limits cap, LimitRange makes both automatic — and a quota is what stops a tenant gaming the system with a hundred small pods."

---

### Q5: What does a ResourceQuota actually cap — and what does it miss?

**How to Answer:**

"I'd say a quota caps the totals per namespace: total CPU and memory requested, total pods, total Services, total PVCs — the aggregate, not any single pod. It's the budget that makes requests meaningful: with a quota of 10 CPU, a tenant can't schedule an 11th CPU of requests no matter how small each pod is. What it misses is just as important: it doesn't cap actual usage, only requests — a tenant can request little and burst to its limits. It doesn't cap the apiserver either — a tenant can still spam API calls — and it doesn't stop one noisy pod from filling a node's disk or saturating the network. My line: a quota is a budget on requests, not a fence on behaviour — it stops the scheduling, not the runtime."

```bash
# Quota on the namespace: 10 CPU requested, 20Gi memory requested, 20 pods max.
kubectl create quota team-checkout-quota --hard=requests.cpu=10,requests.memory=20Gi,pods=20 -n team-checkout
kubectl describe quota team-checkout-quota -n team-checkout
# Used vs Hard — when Used hits Hard, new pods stay Pending with "exceeded quota".
```

**Key Point:** "A quota budgets requests per namespace — it stops overscheduling, not runtime abuse, because it caps what pods ask for, not what they actually use."

---

### Q6: PriorityClasses and preemption — what happens when the cluster is full?

**How to Answer:**

"I'd say priority is how the scheduler decides who gets the last seat — and preemption is how it takes a seat back. A PriorityClass gives a pod a number; when the cluster is full and a high-priority pod can't schedule, the scheduler evicts lower-priority pods to make room. The classic setup is three tiers: system-critical for the platform itself, production workloads in the middle, and batch or best-effort at the bottom. The trap is giving everything high priority — then nothing can preempt anything and you're back to first-come-first-served. And preemption without a PDB is dangerous: evicting a pod that has no budget can take a service down. My line: priority decides who gets in, preemption decides who gets kicked out — and a tier where everything is critical is a tier where nothing is."

```yaml
# Three tiers: platform first, production second, batch last.
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: tenant-batch
value: 1000
globalDefault: false
description: "Batch and best-effort tenant work — preemptible by production."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: tenant-production
value: 10000
globalDefault: false
description: "Tenant production workloads — can preempt batch, never the platform."
```

**Key Point:** "Priority decides who gets the last seat, preemption takes a seat back — and if everything is high priority, nothing can preempt anything."

---

## Isolation: Network, Identity & Nodes

### Q7: How do you stop tenants' pods talking to each other?

**How to Answer:**

"I'd say by default they can — Kubernetes networking is flat, and a pod in namespace A can reach a Service in namespace B by name. The fix is NetworkPolicy, and the fix has to start with a default-deny: a policy that selects all pods in the namespace and allows nothing, then explicit allow rules on top. A good tenant policy allows DNS and the platform's monitoring, allows traffic inside the namespace, and allows only the named ingress from the API gateway. The trap is writing allow rules and forgetting the default-deny — without it, the allows are decoration and everything else still flows. And policies are enforced by the CNI, not the apiserver — so I'd check the CNI actually supports them before promising isolation. My line: default-deny first, then explicit allows — an allow list without a deny is just a suggestion."

```yaml
# Default-deny for the tenant namespace, then allow only what's named.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: team-checkout
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace
  namespace: team-checkout
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {}   # traffic from pods in this namespace only
```

**Key Point:** "Default-deny first, then explicit allows — and remember policies are enforced by the CNI, so check the CNI supports them before promising isolation."

---

### Q8: How do you stop team A reading team B's secrets and deployments?

**How to Answer:**

"I'd say with RBAC scoped to the namespace, and the golden rule is: no ClusterRoleBindings for tenants, ever. Each tenant gets a Role in their own namespace — create pods, read their own ConfigMaps and Secrets — and a RoleBinding that ties it to their group. A ClusterRole is fine as a template, but it must be bound per-namespace, because a ClusterRoleBinding makes that role apply cluster-wide. The other half is auditing: I'd enable audit logs on the apiserver and alert on any tenant hitting another namespace's resources. And the one people forget is the default service account — it can list things in its own namespace, so a compromised pod starts with read access unless you lock it down. My line: namespace-scoped Roles, per-namespace bindings, audit everything — and never let a tenant's binding escape its namespace."

```yaml
# Tenant role: full control inside their namespace, nothing outside it.
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tenant-developer
  namespace: team-checkout
rules:
- apiGroups: ["", "apps"]
  resources: ["pods", "services", "deployments", "configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: team-checkout-devs
  namespace: team-checkout
subjects:
- kind: Group
  name: team-checkout
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: tenant-developer
  apiGroup: rbac.authorization.k8s.io
```

**Key Point:** "Namespace-scoped Roles bound per-namespace, audit everything, and never a ClusterRoleBinding for a tenant — a binding that escapes its namespace breaks the whole model."

---

### Q9: How do you keep one tenant's noisy pod off another tenant's nodes?

**How to Answer:**

"I'd say with taints and tolerations, because scheduling is the only real node fence. Taint a node pool for a tenant, and only pods that tolerate the taint can schedule there — everyone else is kept out. The pattern is usually dedicated node pools per big tenant, a shared pool for the small ones, and a taint on the platform's own nodes so tenant pods never land next to the control-plane components. The mistake is relying on node affinity alone — affinity is a preference the scheduler can ignore when it's busy, while a taint is a hard rule. And there's a cost: dedicated pools waste capacity when a tenant is quiet, which is the same trade-off as separate clusters, just smaller. My line: taints are the hard fence, affinity is a soft wish — and dedicated pools trade utilisation for isolation."

```bash
# Taint the tenant pool; only pods that tolerate it can land there.
kubectl taint nodes -l tenant=team-payments dedicated=team-payments:NoSchedule
# The tenant's Deployment then needs this toleration to schedule there:
# tolerations:
# - key: dedicated
#   operator: Equal
#   value: team-payments
#   effect: NoSchedule
kubectl get pods -n team-payments -o wide   # all on the tainted pool
```

**Key Point:** "Taints are the hard node fence, affinity is a soft wish — and dedicated pools trade utilisation for isolation, so use them for big tenants, not every team."

---

## Cost, Self-Service & Day-2

### Q10: How do you charge tenants back for what they actually use?

**How to Answer:**

"I'd say start with labels, because you can't charge for what you can't attribute. Every namespace gets a tenant label, every pod inherits it, and then the cost tool — Kubecost, OpenCost — reads requests, usage and the cloud bill and splits it per namespace. The honest debate is requests vs usage: charging on requests is predictable and rewards right-sizing, charging on usage is fairer but spiky. The trap is charging on limits — a tenant with a 4-CPU limit that uses 0.1 CPU gets a bill for capacity it never touched. And the numbers only work if requests are real — a tenant that requests 10 millicores and uses 2 CPUs is getting a free ride. My line: label everything, charge on requests with usage shown alongside, and fix the requests before arguing about the bill."

**Key Point:** "Label everything, charge on requests with usage shown alongside — and fix the requests first, because a tenant that under-requests is getting a free ride."

---

### Q11: How do you give tenants self-service without giving them cluster-admin?

**How to Answer:**

"I'd say the answer is never more RBAC — it's a layer above RBAC. The platform team builds golden paths: a Git repo per tenant where a pull request creates a namespace, a quota, a RoleBinding and a NetworkPolicy, and ArgoCD applies it. The tenant never touches kubectl against the shared cluster; they open a PR, the platform's policy checks run, and the change lands. For tenants that need control-plane freedom — their own CRDs, their own operators — a virtual cluster gives them an apiserver of their own while the workloads still run on the shared nodes. The line I'd draw in the interview: self-service is a paved path with guardrails, not a wider permission — the moment a tenant needs cluster-admin, they've outgrown multi-tenancy. My line: paved paths and PRs, not wider permissions — a tenant that needs cluster-admin needs their own cluster."

**Key Point:** "Self-service is a paved path with guardrails — a Git PR that provisions the namespace, quota and policies — never a wider permission; a tenant needing cluster-admin needs its own cluster."

---

### Q12: What breaks when tenants share one apiserver and one etcd?

**How to Answer:**

"I'd say the control plane is the shared resource nobody quotas. One tenant's runaway controller can list-watch everything and flood the apiserver, and every tenant feels the latency. Etcd is the same story: a tenant creating thousands of objects — or one controller in a hot loop — grows the watch load for everyone. The defences are boring but they work: API priority and fairness to cap per-user request rates, audit logs to find the noisy tenant, and admission policies that reject absurd objects — a ConfigMap the size of a novel, a thousand CRDs from one tenant. And the platform's own components get the highest priority class, so a tenant storm can't starve the controllers. My line: the apiserver is the one resource quotas don't cover — so cap it with priority and fairness, and keep the platform's own components first in line."

**Key Point:** "The apiserver is the one resource quotas don't cover — cap it with API priority and fairness, audit the noisy tenant, and keep platform components first in line."

---

## Multi-Tenancy in Production

### Q13: Walk me through onboarding a new team onto a shared production cluster.

**How to Answer:**

"I'd run it as a checklist, because onboarding is where a missed step becomes an incident. First the namespace, with the tenant label and a LimitRange so every pod gets defaults. Then the ResourceQuota — the budget — and the PriorityClass tier for their workloads. Then RBAC: a Role and a RoleBinding for their group, never a ClusterRoleBinding. Then the NetworkPolicy: default-deny plus the allows for DNS, monitoring and their ingress. Then the node story: shared pool by default, a tainted dedicated pool if they're big or noisy. Then observability: their dashboards, their alerts, their cost view — because a tenant that can't see its own usage will blame the platform. And finally the runbook: who pages whom when their pods get preempted. My line: namespace, defaults, quota, RBAC, network policy, nodes, observability — in that order, every time, no shortcuts."

**Key Point:** "Onboard in order — namespace, defaults, quota, RBAC, network policy, nodes, observability — every time, no shortcuts, because a missed step becomes an incident."
