# Kubernetes Scheduler Deep Dive — Hands-On Lab

Nine drills that turn scheduler answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a local multi-node cluster — `kind` with 3 workers works. Create it once:

```bash
cat > kind-3node.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
- role: worker
EOF
kind create cluster --config kind-3node.yaml --name sched-lab
kubectl get nodes
```

---

## Exercise 1: Watch the scheduler place a pod

**Goal:** See the scheduling cycle happen — a pod with no node gets one, and the event trail proves it.

**Steps:**

```bash
kubectl run web --image=nginx --restart=Never
kubectl get pod web -o wide -w
# In another terminal, watch the decision land:
kubectl get events --field-selector involvedObject.name=web --sort-by=.lastTimestamp
kubectl describe pod web | grep -A 6 Events
```

**Expected output:** The pod goes Pending, then Running on one of the workers. The events show `Scheduled` with `Successfully assigned default/web to kind-worker2` — that line is the Bind step finishing.

**Why it matters:** This is Q1 made concrete — the scheduler's whole job is that one `Successfully assigned` line, and the kubelet does the rest.

---

## Exercise 2: Make a pod unschedulable, then read the reason

**Goal:** Produce a Pending pod on purpose and read the FailedScheduling event like an interviewer expects you to.

**Steps:**

```bash
cat > too-big.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: too-big}
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests: {cpu: "64", memory: 128Gi}
EOF
kubectl apply -f too-big.yaml
kubectl describe pod too-big | grep -A 6 Events
kubectl delete pod too-big
```

**Expected output:** The event reads `0/4 nodes are available: 4 Insufficient cpu, 4 Insufficient memory` — the Filter step rejecting every node, with the reason named.

**Why it matters:** This is Q8 — Pending is a scheduling answer, not a mystery, and the event names the cause.

---

## Exercise 3: Node affinity — hard rule vs soft preference

**Goal:** Feel the difference between requiredDuringScheduling and preferredDuringScheduling.

**Steps:**

```bash
kubectl label node kind-worker2 disk=ssd --overwrite
# Hard rule: only SSD nodes.
cat > affinity-hard.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: ssd-only}
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - {key: disk, operator: In, values: [ssd]}
  containers:
  - {name: app, image: nginx}
EOF
kubectl apply -f affinity-hard.yaml
kubectl get pod ssd-only -o wide
# Now the soft version — remove the label and watch it land anywhere.
kubectl label node kind-worker2 disk-
kubectl delete pod ssd-only
```

**Expected output:** The hard-rule pod lands on kind-worker2, the labelled node. With the label removed, an identical pod with only a preferred affinity would schedule on any node.

**Why it matters:** This is Q4 — required is a gate, preferred is a nudge, and confusing them is how pods go Pending in production.

---

## Exercise 4: Anti-affinity — three replicas, three nodes

**Goal:** Prove that pod anti-affinity actually spreads replicas instead of trusting the YAML.

**Steps:**

```bash
cat > spread.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: spread}
spec:
  replicas: 3
  selector: {matchLabels: {app: spread}}
  template:
    metadata: {labels: {app: spread}}
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector: {matchLabels: {app: spread}}
            topologyKey: kubernetes.io/hostname
      containers:
      - {name: app, image: nginx}
EOF
kubectl apply -f spread.yaml
kubectl get pods -l app=spread -o wide
kubectl delete deploy spread
```

**Expected output:** Three pods on three different nodes. If you scale to 4 replicas, the fourth stays Pending — there are only 3 nodes and the rule is required, not preferred.

**Why it matters:** This is Q5 — anti-affinity is how one node dying costs you one replica, and the scale-to-4 trap is the interview follow-up.

---

## Exercise 5: Taint a node and watch pods avoid it

**Goal:** Reserve a node with a taint, then let exactly one workload back in with a toleration.

**Steps:**

```bash
kubectl taint nodes kind-worker3 dedicated=ci:NoSchedule
kubectl run plain --image=nginx --restart=Never
kubectl get pod plain -o wide   # lands on worker or worker2, never worker3
# Now a pod that tolerates the taint:
cat > tolerated.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: ci-job}
spec:
  tolerations:
  - {key: dedicated, operator: Equal, value: ci, effect: NoSchedule}
  nodeSelector: {kubernetes.io/hostname: kind-worker3}
  containers:
  - {name: app, image: nginx}
EOF
kubectl apply -f tolerated.yaml
kubectl get pod ci-job -o wide  # lands on kind-worker3
kubectl taint nodes kind-worker3 dedicated=ci:NoSchedule-
kubectl delete pod plain ci-job
```

**Expected output:** The plain pod avoids worker3; the tolerated pod lands on it. Removing the taint returns the node to the general pool.

**Why it matters:** This is Q6 — taints are how a node pool stays reserved, and tolerations are the admission ticket.

---

## Exercise 6: Topology spread across zones

**Goal:** Spread a deployment evenly across failure domains and see maxSkew enforced.

**Steps:**

```bash
kubectl label node kind-worker  topology.kubernetes.io/zone=zone-a --overwrite
kubectl label node kind-worker2 topology.kubernetes.io/zone=zone-b --overwrite
kubectl label node kind-worker3 topology.kubernetes.io/zone=zone-c --overwrite
cat > zone-spread.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: zoned}
spec:
  replicas: 6
  selector: {matchLabels: {app: zoned}}
  template:
    metadata: {labels: {app: zoned}}
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector: {matchLabels: {app: zoned}}
      containers:
      - {name: app, image: nginx}
EOF
kubectl apply -f zone-spread.yaml
kubectl get pods -l app=zoned -o wide
kubectl delete deploy zoned
```

**Expected output:** Two pods per zone — 6 pods, maxSkew 1, perfectly even. Scale to 7 and the seventh goes to any zone (skew stays 1); scale to 5 and the distribution is 2-2-1.

**Why it matters:** This is Q7 — spread constraints are the grown-up version of anti-affinity, and maxSkew is the number interviewers ask about.

---

## Exercise 7: Preemption — a critical pod evicts a best-effort one

**Goal:** Watch a high-priority pod push a low-priority pod off a full node.

**Steps:**

```bash
# Fill a node with a low-priority pod that requests almost everything.
kubectl label node kind-worker2 fillme=yes --overwrite
cat > filler.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: filler}
spec:
  nodeSelector: {fillme: "yes"}
  containers:
  - name: app
    image: nginx
    resources: {requests: {cpu: "3", memory: 6Gi}}
EOF
kubectl apply -f filler.yaml
# Priority class + a critical pod that needs the same node.
cat > priority.yaml <<'EOF'
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: {name: checkout-critical}
value: 1000000
globalDefault: false
description: "Checkout and payments only."
---
apiVersion: v1
kind: Pod
metadata: {name: checkout}
spec:
  priorityClassName: checkout-critical
  nodeSelector: {fillme: "yes"}
  containers:
  - name: app
    image: nginx
    resources: {requests: {cpu: "3", memory: 6Gi}}
EOF
kubectl apply -f priority.yaml
kubectl get pods -o wide | grep -E "filler|checkout"
kubectl get events --sort-by=.lastTimestamp | grep -i preempt
kubectl delete pod filler checkout; kubectl delete priorityclass checkout-critical
kubectl label node kind-worker2 fillme-
```

**Expected output:** The filler pod is evicted and the checkout pod takes its place. The events show a `Preempted` reason naming the victim.

**Why it matters:** This is Q9 — preemption is the scheduler's eviction power, and it only works when priorities are honest.

---

## Exercise 8: Debug a pod that will not schedule

**Goal:** Run the full debug chain from Q13 on a pod with three things wrong at once.

**Steps:**

```bash
cat > broken.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: broken}
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - {key: disk, operator: In, values: [nvme-only]}
  containers:
  - name: app
    image: nginx
    resources: {requests: {cpu: "32"}}
EOF
kubectl apply -f broken.yaml
# Step 1: the event. Step 2: node labels. Step 3: node capacity.
kubectl describe pod broken | grep -A 6 Events
kubectl get nodes --show-labels | grep -E "NAME|disk"
kubectl describe node kind-worker | grep -E "Allocatable" -A 4
kubectl delete pod broken
```

**Expected output:** The event lists two reasons — `0/4 nodes are available: 1 node(s) didn't match Pod's node affinity/selector, 4 Insufficient cpu` — and the node dump confirms no node has the label and no node has 32 CPUs.

**Why it matters:** This is Q13 — pod event first, node state second, scheduler logs third. In an interview, doing it in this order is the answer.

---

## Exercise 9: Descheduler — fix a lopsided cluster by hand

**Goal:** See the drift the scheduler never fixes, then fix it the way the descheduler would.

**Steps:**

```bash
# Cordon two workers so everything piles onto one node.
kubectl cordon kind-worker2 kind-worker3
kubectl create deploy pile --image=nginx --replicas=3
kubectl get pods -l app=pile -o wide   # all three on kind-worker
kubectl uncordon kind-worker2 kind-worker3
# Everything still sits on one node — the scheduler never rebalances.
kubectl get pods -l app=pile -o wide
# Evict one pod by hand (what the descheduler does, respecting the rollout).
kubectl delete pod -l app=pile --field-selector=status.phase=Running | head -1
kubectl get pods -l app=pile -o wide   # the replacement lands on a freed node
kubectl delete deploy pile
```

**Expected output:** After uncordoning, all three pods stay on the same node — the scheduler placed them once and never looks back. Deleting one lets the replacement spread to a freed node.

**Why it matters:** This is Q12 — placement drift is permanent until something evicts, which is exactly why the descheduler exists.
