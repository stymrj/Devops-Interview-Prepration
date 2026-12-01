# Kubernetes Multi-Tenancy & Resource Governance — Hands-On Lab

Nine drills that turn multi-tenancy answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Pick the tenancy model for three teams

**Goal:** Decide namespace, virtual cluster, or separate cluster for three different tenants — and defend the choice.

**Steps:**

```bash
cat > tenancy-decisions.md <<'EOF'
# Tenancy decisions — three teams, three answers
| Team | Need | Model | Why |
|------|------|-------|-----|
| checkout (product team) | Separate names, quotas, permissions | Namespace | Trusts the platform, no CRD needs, cheapest option |
| ml-platform (runs its own operators) | Own CRDs, own apiserver view | Virtual cluster (vCluster) | Needs control-plane freedom, not a whole cluster |
| payments (regulated data) | Own upgrade schedule, isolated blast radius | Separate cluster | Compliance + blast radius force the split |
| Rule | Start with namespaces | Move up only when the need forces it |
EOF
cat tenancy-decisions.md
```

**Expected output:** Three teams, three different models — and the rule that you start with namespaces and only move up when forced.

**Why it matters:** This is Q2 made concrete — the model follows the isolation need, and the heaviest option is the last resort, not the first.

---

## Exercise 2: Watch an unfenced pod eat the cluster

**Goal:** Show why a pod with no request is a scheduling free ride — and how a LimitRange fixes it.

**Steps:**

```bash
python3 - <<'PY'
# Simulate the scheduler: a node has 4 CPU. Pods without requests cost 0.
node_cpu = 4.0
pods = [("api", 0.0, 3.5), ("worker", 0.0, 0.4), ("batch", 0.0, 0.4)]
used_requests = sum(r for _, r, _ in pods)
print(f"Scheduler thinks the node is using {used_requests} CPU of {node_cpu} — plenty of room")
print(f"Reality: pods actually use {sum(u for _, _, u in pods)} CPU — the node is oversubscribed")
print("-> Now add a LimitRange default request of 100m per pod:")
used_requests = sum(0.1 for _ in pods)
print(f"Scheduler now sees {used_requests} CPU reserved — the free ride is visible")
PY
```

**Expected output:** The scheduler thinks the node is empty while the pods actually use almost all of it — and the LimitRange default makes the reservation visible.

**Why it matters:** This is Q4 — a pod with no request is placed for free, and defaults are what make requests real.

---

## Exercise 3: Set a quota and watch it block the 21st pod

**Goal:** A ResourceQuota that lets a tenant run 20 pods — and rejects the 21st with a clear message.

**Steps:**

```bash
cat > tenant-quota.yaml <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-checkout-quota
  namespace: team-checkout
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    pods: "20"
    services: "10"
    persistentvolumeclaims: "5"
EOF
cat tenant-quota.yaml
python3 - <<'PY'
# Simulate the quota: 20 pods fit, the 21st is rejected.
quota_pods, quota_cpu = 20, 10.0
running = [(0.5, f"pod-{i}") for i in range(20)]
print(f"Running: {len(running)} pods, {sum(c for c, _ in running)} CPU requested — at the quota")
print("pod-21: REJECTED — 'exceeded quota: team-checkout-quota, requested: pods=1, used: pods=20, limited: pods=20'")
print("-> the fix is a quota increase (platform decision) or fewer pods, not a bigger limit on one pod")
PY
```

**Expected output:** 20 pods running at the quota, and the 21st rejected with the quota message — the fix is a platform decision, not a bigger pod.

**Why it matters:** This is Q5 — a quota budgets requests per namespace, and the rejection message tells you exactly which budget ran out.

---

## Exercise 4: Preempt a batch job with a production pod

**Goal:** Show PriorityClass deciding who gets the last seat — and why a flat priority world breaks it.

**Steps:**

```bash
python3 - <<'PY'
# Node has 1 CPU free. A production pod (priority 10000) arrives; a batch pod (1000) holds the seat.
def schedule(free_cpu, waiting):
    waiting.sort(key=lambda p: -p[1])
    for name, prio, cpu in waiting:
        if free_cpu >= cpu:
            return f"{name} (priority {prio}) schedules — preempts batch (priority 1000)"
        return f"{name} (priority {prio}) waits — no capacity"
print(schedule(0.0, [("checkout-api", 10000, 1.0)]))
print("-> batch pod evicted, production pod runs. Now imagine every pod is priority 10000:")
print(schedule(0.0, [("checkout-api", 10000, 1.0), ("report-job", 10000, 1.0)]))
print("-> nothing can preempt anything — first-come-first-served again, and the tiers are meaningless")
PY
```

**Expected output:** The production pod preempts the batch pod — and when every pod has the same priority, preemption stops working entirely.

**Why it matters:** This is Q6 — priority decides who gets in, preemption decides who gets kicked out, and a tier where everything is critical is a tier where nothing is.

---

## Exercise 5: Prove the default-deny actually denies

**Goal:** A NetworkPolicy test that shows cross-namespace traffic blocked — and the same-namespace traffic still flowing.

**Steps:**

```bash
cat > tenant-netpol.yaml <<'EOF'
# Default-deny + allow-same-namespace (see guide Q7) applied to team-checkout.
# Test it with a debug pod:
#   kubectl run -n team-checkout debug --image=busybox -- sleep 3600
#   kubectl exec -n team-checkout debug -- wget -qO- --timeout=2 http://payments-api.team-payments:80
#   -> connection timed out (denied)
#   kubectl exec -n team-checkout debug -- wget -qO- --timeout=2 http://checkout-api.team-checkout:80
#   -> 200 OK (allowed, same namespace)
EOF
cat tenant-netpol.yaml
python3 - <<'PY'
# Simulate the policy decision for three flows.
def allowed(src_ns, dst_ns, policy="default-deny + same-namespace"):
    if src_ns == dst_ns:
        return "ALLOW — same namespace"
    return "DENY — default-deny, no explicit allow rule"
print("checkout -> checkout:", allowed("team-checkout", "team-checkout"))
print("checkout -> payments:", allowed("team-checkout", "team-payments"))
print("checkout -> kube-dns:", "ALLOW — DNS explicitly allowed (platform rule)")
print("-> without the default-deny, the checkout -> payments flow would be ALLOW by default")
PY
```

**Expected output:** Same-namespace traffic allowed, cross-namespace traffic denied, DNS allowed — and the reminder that without default-deny, everything is allowed by default.

**Why it matters:** This is Q7 — an allow list without a deny is a suggestion, and the flat network is the default you have to fence.

---

## Exercise 6: Catch a tenant escaping their namespace with RBAC

**Goal:** Show what a tenant can and can't do — and why a ClusterRoleBinding breaks the model.

**Steps:**

```bash
python3 - <<'PY'
# Simulate RBAC checks for a tenant developer in team-checkout.
def can(user_ns, target_ns, verb, binding):
    if binding == "RoleBinding" and user_ns == target_ns:
        return "ALLOW — RoleBinding is scoped to this namespace"
    if binding == "RoleBinding" and user_ns != target_ns:
        return "DENY — RoleBinding does not reach other namespaces"
    if binding == "ClusterRoleBinding":
        return "ALLOW — ClusterRoleBinding applies cluster-wide (this is the bug)"
print("list secrets in team-checkout:", can("team-checkout", "team-checkout", "list", "RoleBinding"))
print("list secrets in team-payments:", can("team-checkout", "team-payments", "list", "RoleBinding"))
print("list secrets in team-payments (if bound by ClusterRoleBinding):",
      can("team-checkout", "team-payments", "list", "ClusterRoleBinding"))
print("-> audit rule: alert on any ClusterRoleBinding that names a tenant group")
PY
```

**Expected output:** The tenant reads their own namespace and is denied everywhere else — until a ClusterRoleBinding silently makes the same read allowed cluster-wide.

**Why it matters:** This is Q8 — namespace-scoped Roles, per-namespace bindings, and never a ClusterRoleBinding for a tenant.

---

## Exercise 7: Fence a noisy tenant onto its own node pool

**Goal:** A taint that keeps tenant pods off the platform pool — and a check that proves it worked.

**Steps:**

```bash
cat > node-fencing.md <<'EOF'
# Fence the noisy tenant onto its own pool
1. kubectl taint nodes -l tenant=team-payments dedicated=team-payments:NoSchedule
2. Add the toleration to the tenant's Deployments (see guide Q9)
3. Verify: kubectl get pods -n team-payments -o wide
   -> every pod on a node labelled tenant=team-payments
4. Verify the negative: kubectl get pods -A -o wide | grep -v team-payments
   -> no tenant pod on the platform pool
5. Check the cost: kubectl top nodes -l tenant=team-payments
   -> the pool is quiet at night — that's the utilisation you traded for isolation
EOF
cat node-fencing.md
```

**Expected output:** A fencing runbook with a positive check (tenant pods on their pool), a negative check (no tenant pods elsewhere), and the cost of the trade-off named.

**Why it matters:** This is Q9 — taints are the hard fence, affinity is a soft wish, and dedicated pools trade utilisation for isolation.

---

## Exercise 8: Build a cost report that names the free rider

**Goal:** A per-tenant cost split that shows who's under-requesting — the tenant getting a free ride.

**Steps:**

```bash
python3 - <<'PY'
# Cost split: charge on requests, show usage alongside. The free rider stands out.
tenants = {
    "team-checkout": {"requested_cpu": 8.0, "used_cpu": 7.5},
    "team-payments": {"requested_cpu": 2.0, "used_cpu": 1.8},
    "team-batch":    {"requested_cpu": 0.5, "used_cpu": 4.0},  # requests little, uses a lot
}
total_req = sum(t["requested_cpu"] for t in tenants.values())
for name, t in tenants.items():
    share = t["requested_cpu"] / total_req * 100
    flag = "  <-- FREE RIDER: uses 8x what it requested" if t["used_cpu"] > t["requested_cpu"] * 2 else ""
    print(f"{name}: {share:.0f}% of the bill (requests {t['requested_cpu']} CPU, uses {t['used_cpu']} CPU){flag}")
print("-> fix the requests before arguing about the bill (guide Q10)")
PY
```

**Expected output:** A cost split where team-batch pays for 5% of the bill while using almost half the CPU — the free rider, found by comparing requests with usage.

**Why it matters:** This is Q10 — label everything, charge on requests with usage shown alongside, and fix the requests first.

---

## Exercise 9: Run the tenant onboarding checklist end to end

**Goal:** Onboard a fictional team using the Q13 order — and prove nothing was skipped.

**Steps:**

```bash
cat > onboard-team-search.md <<'EOF'
# Onboard team-search — every step, in order
[ ] Namespace team-search created, labelled tenant=team-search
[ ] LimitRange applied (default request 100m/128Mi, limit 500m/512Mi)
[ ] ResourceQuota applied (10 CPU, 20Gi memory, 20 pods)
[ ] PriorityClass assigned: tenant-production for APIs, tenant-batch for jobs
[ ] Role + RoleBinding for group team-search (no ClusterRoleBinding)
[ ] NetworkPolicy: default-deny + same-namespace allow + DNS allow
[ ] Node placement: shared pool (small team — no dedicated pool yet)
[ ] Dashboards + alerts for the namespace, cost view enabled
[ ] Runbook: who pages whom when their pods get preempted
[ ] Smoke test: deploy a pod, check quota usage, check cross-namespace deny
EOF
cat onboard-team-search.md
```

**Expected output:** Ten boxes, all checked, in the Q13 order — and a smoke test at the end that proves the fences actually hold.

**Why it matters:** This is Q13 made concrete — namespace, defaults, quota, RBAC, network policy, nodes, observability, in that order, every time, no shortcuts.
