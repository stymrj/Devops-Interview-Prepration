# Kubernetes Scheduler Deep Dive Interview Preparation Guide

*How to Answer Kubernetes Scheduler Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [How Scheduling Actually Works](#how-scheduling-actually-works)
2. [Controlling Placement](#controlling-placement)
3. [When Scheduling Goes Wrong](#when-scheduling-goes-wrong)
4. [Advanced Scheduling](#advanced-scheduling)
5. [The Scheduler in Production](#the-scheduler-in-production)

---

## How Scheduling Actually Works

### Q1: What does kube-scheduler actually do?

**How to Answer:**

"I'd say the scheduler's only job is answering one question — which node should this pod run on — and it does it for every pod that has no node assigned yet. It watches the API server for pods with an empty nodeName, runs them through a scheduling cycle, and then tells the API server to bind the pod to the winning node. It never starts the pod itself — the kubelet on that node sees the binding and pulls the images. And it only places pods once — if a pod needs moving later, that's a delete-and-recreate, not the scheduler's job. My line: the scheduler answers one question — which node for this pod — then binds it and walks away, and the kubelet does the actual starting."

**Key Point:** "The scheduler answers one question — which node for this pod — then binds it and walks away, and the kubelet does the actual starting."

---

### Q2: How does the scheduler pick a node — filtering or scoring?

**How to Answer:**

"I'd say it happens in two passes. First, filtering throws out every node that can't run the pod — not enough CPU or memory for the requests, wrong labels, tainted without a toleration, a port already in use, a volume that can't attach there. Whatever survives goes to scoring, where each plugin gives the node points — spread pods across nodes, prefer nodes that already have the image, favour the least-loaded node. The highest score wins, and ties break by picking the first node in the list. My line: filtering throws out every node that can't run the pod, scoring ranks the survivors, and the highest score wins — so a pod lands on the best node that is actually able to take it."

**Key Point:** "Filtering throws out every node that can't run the pod, scoring ranks the survivors, and the highest score wins — so a pod lands on the best node that is actually able to take it."

---

### Q3: What are scheduler plugins, and how is the scheduling framework organised?

**How to Answer:**

"I'd say the framework is a pipeline of extension points, and a plugin hooks into one or more of them. The cycle runs QueueSort, then PreFilter, Filter, PostFilter, PreScore, Score, NormalizeScore, Reserve, Permit, PreBind, and finally Bind — each step has a clear contract. The built-in plugins cover the common cases — NodeResourcesFit checks requests against allocatable, NodeAffinity checks your affinity rules, TaintToleration checks taints. If the built-ins don't cover your case, you write a plugin for one extension point and register it in a scheduler profile — you never fork the scheduler. My line: the framework is a pipeline of extension points — Filter, Score, Reserve, Permit, Bind — and you extend it with a plugin at one point, never by forking the scheduler."

**Key Point:** "The framework is a pipeline of extension points — Filter, Score, Reserve, Permit, Bind — and you extend it with a plugin at one point, never by forking the scheduler."

---

## Controlling Placement

### Q4: nodeSelector vs node affinity — when do you use which?

**How to Answer:**

"I'd say nodeSelector is the simple version — one map of label equals value, and the pod only lands on nodes matching all of them. Node affinity is the same idea with real power: requiredDuringScheduling for hard rules, preferredDuringScheduling for soft ones with weights, and operators like In, NotIn, Exists, and Gt. The classic example is GPU nodes — a required affinity for accelerator=nvidia gets you the GPU pool, and a preferred affinity for a cheaper instance family nudges the rest. My line: nodeSelector is one simple label match, node affinity is the same idea with hard rules, soft weighted preferences, and real operators — use affinity the moment the rule is anything more than a single label."

```yaml
# Hard rule: only GPU nodes. Soft rule: prefer the cheaper family.
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - {key: accelerator, operator: In, values: [nvidia-t4]}
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 50
      preference:
        matchExpressions:
        - {key: instance-family, operator: In, values: [spot-cheap]}
```

**Key Point:** "nodeSelector is one simple label match, node affinity is the same idea with hard rules, soft weighted preferences, and real operators — use affinity the moment the rule is anything more than a single label."

---

### Q5: How do pod affinity and anti-affinity work?

**How to Answer:**

"I'd say pod affinity answers a different question from node affinity — not which node, but which pods should sit near or far from each other. Pod affinity pulls pods together: your app pod wants to land on a node that already runs its cache pod, so they share a node and talk over localhost. Pod anti-affinity pushes them apart: three replicas of the same app should never share one node, so one node dying costs you one replica, not the service. Both use a topologyKey — kubernetes.io/hostname for one node, topology.kubernetes.io/zone for one zone. My line: node affinity picks the node, pod affinity picks the neighbours — affinity pulls pods together, anti-affinity spreads them, and the topologyKey decides how far apart counts as apart."

```yaml
# Never put two replicas of this app on the same node.
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels: {app: checkout}
      topologyKey: kubernetes.io/hostname
```

**Key Point:** "Node affinity picks the node, pod affinity picks the neighbours — affinity pulls pods together, anti-affinity spreads them, and the topologyKey decides how far apart counts as apart."

---

### Q6: What are taints and tolerations, and when do you use them?

**How to Answer:**

"I'd say taints are the node's way of saying stay away unless you really belong here. You taint a node — say dedicated=gpu:NoSchedule — and only pods with a matching toleration can be scheduled on it, so your GPU pool never fills up with random web pods. NoSchedule blocks new pods, PreferNoSchedule just discourages them, and NoExecute also evicts pods already running there that don't tolerate it. The toleration can carry a tolerationSeconds, so a pod survives a NoExecute taint for five minutes and then gets evicted — that's how you drain gracefully. My line: taints are the node saying stay away unless you belong here — NoSchedule blocks new pods, NoExecute evicts running ones too, and tolerations are the admission ticket."

```bash
# Reserve a node pool for GPU work only.
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule
# A pod tolerates it for 300s after a NoExecute taint before eviction.
# tolerations:
# - {key: dedicated, operator: Equal, value: gpu, effect: NoExecute, tolerationSeconds: 300}
```

**Key Point:** "Taints are the node saying stay away unless you belong here — NoSchedule blocks new pods, NoExecute evicts running ones too, and tolerations are the admission ticket."

---

### Q7: What are pod topology spread constraints?

**How to Answer:**

"I'd say topology spread constraints are anti-affinity grown up — instead of just 'not the same node', you say how evenly pods must spread across zones, nodes, or racks. You set a maxSkew, like 1, so no zone ever has more than one pod more than any other zone, and a topologyKey like topology.kubernetes.io/zone. WhenUnsatisfiable decides what happens when perfect spread is impossible — DoNotSchedule keeps the pod pending, ScheduleAnyway places it and logs the skew. One gotcha: if your label selector matches zero pods, the constraint silently does nothing. My line: spread constraints say how evenly pods must sit across zones or nodes — maxSkew of 1 means no zone is ever more than one pod ahead, and DoNotSchedule means the pod waits rather than pile up."

```yaml
# Spread evenly across zones, never more than 1 pod of skew.
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels: {app: checkout}
```

**Key Point:** "Spread constraints say how evenly pods must sit across zones or nodes — maxSkew of 1 means no zone is ever more than one pod ahead, and DoNotSchedule means the pod waits rather than pile up."

---

## When Scheduling Goes Wrong

### Q8: Why is my pod stuck in Pending?

**How to Answer:**

"I'd say Pending almost always means the scheduler tried and found nowhere to put it, and the event on the pod tells you exactly why. The first thing I run is kubectl describe pod and read the FailedScheduling event — '0/3 nodes are available' followed by the reasons, like Insufficient cpu, node selector mismatch, or a taint nobody tolerates. The usual suspects are requests bigger than any node, a PVC that can't bind, an affinity rule no node satisfies, or a node pool that ran out of capacity. Fix the cause, not the symptom — lower the request, fix the label, add capacity — and the pod schedules on its own. My line: Pending means the scheduler found nowhere to put it — describe the pod, read the FailedScheduling event, and fix the cause it names, because the scheduler will retry on its own."

```bash
# The event names the exact reason — read it before changing anything.
kubectl describe pod checkout-7d9f6b4c5-x2k9p | grep -A 5 Events
kubectl get nodes --show-labels | grep -E "NAME|accelerator"
```

**Key Point:** "Pending means the scheduler found nowhere to put it — describe the pod, read the FailedScheduling event, and fix the cause it names, because the scheduler will retry on its own."

---

### Q9: How does preemption work, and when does it hurt?

**How to Answer:**

"I'd say preemption is how a high-priority pod gets a node that is full — the scheduler evicts lower-priority pods to make room. Priority comes from PriorityClass, and the default preemptionPolicy is PreemptLowerPriority, so a critical pod can push out best-effort ones. The scheduler picks victims carefully — lowest priority first, and it never evicts a pod protected by a PodDisruptionBudget if it can avoid it. It hurts when priorities are wrong — a batch job marked system-critical starts evicting your web tier, or preemption loops because the evicted pod immediately reschedules and gets evicted again. My line: preemption lets a high-priority pod evict lower-priority ones to make room — it works when priorities are honest, and it hurts the moment a batch job is marked critical by mistake."

```yaml
# A real priority class — name it for what it protects, not for what it is.
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: {name: checkout-critical}
value: 1000000
globalDefault: false
description: "Checkout and payments only — nothing else gets this."
```

**Key Point:** "Preemption lets a high-priority pod evict lower-priority ones to make room — it works when priorities are honest, and it hurts the moment a batch job is marked critical by mistake."

---

### Q10: What happens when a node runs out of resources — eviction vs scheduling?

**How to Answer:**

"I'd say scheduling and eviction are two different doors — scheduling decides who gets in, the kubelet decides who gets thrown out when the node is under pressure. Scheduling uses requests, so a pod only lands if its requests fit the node's allocatable capacity. But limits are what the pod actually uses, and when a node hits MemoryPressure or DiskPressure, the kubelet evicts pods — best-effort first, then burstable, guaranteed last — to protect the node. That's why requests and limits both matter: requests keep the scheduler honest, limits keep the node alive. My line: scheduling uses requests to decide who gets in, the kubelet uses pressure to decide who gets thrown out — best-effort first, guaranteed last — so honest requests and sane limits are the same safety net."

**Key Point:** "Scheduling uses requests to decide who gets in, the kubelet uses pressure to decide who gets thrown out — best-effort first, guaranteed last — so honest requests and sane limits are the same safety net."

---

## Advanced Scheduling

### Q11: How do scheduler profiles and custom plugins work?

**How to Answer:**

"I'd say a scheduler profile is a named configuration of the scheduler — which plugins run, in which order, with which settings — and you can run several profiles in one scheduler. The default profile runs the built-ins, but you can add a second profile that loads your own plugin, say one that scores nodes by real-time GPU temperature or by your cost data. You write the plugin against one extension point, register it in a KubeSchedulerConfiguration file, and run a second kube-scheduler with that config — you never patch the default scheduler. My line: a profile is a named recipe of plugins — the default profile runs the built-ins, and a second profile with your own plugin handles the special case, without touching the default scheduler."

```yaml
# Two profiles in one scheduler: default, plus a cost-aware one.
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
- schedulerName: cost-aware-scheduler
  pluginConfig:
  - name: NodeResourcesFit
    args: {scoringStrategy: {type: LeastAllocated}}
```

**Key Point:** "A profile is a named recipe of plugins — the default profile runs the built-ins, and a second profile with your own plugin handles the special case, without touching the default scheduler."

---

### Q12: What is the descheduler, and when do you run it?

**How to Answer:**

"I'd say the descheduler fixes what the scheduler can't — drift. The scheduler places a pod once and never revisits it, so after nodes are added, tainted, or drained, your pods sit in a lopsided layout forever. The descheduler evicts pods that violate a policy — a pod whose node lost the label its affinity wanted, a replica that ended up sharing a node after a scale-down, a pod on a node with a new taint. It respects PodDisruptionBudgets, so it never takes down your last replica, and the evicted pod just gets rescheduled somewhere better. My line: the scheduler places a pod once and never looks back — the descheduler evicts pods that drifted out of policy, respects the PDB, and lets the scheduler place them properly the second time."

**Key Point:** "The scheduler places a pod once and never looks back — the descheduler evicts pods that drifted out of policy, respects the PDB, and lets the scheduler place them properly the second time."

---

## The Scheduler in Production

### Q13: How do you debug a scheduling decision end to end?

**How to Answer:**

"I'd say I start from the pod and work outward. kubectl describe pod shows the FailedScheduling event and the exact reason, kubectl get nodes shows labels, taints, and allocatable, and kubectl describe node shows what's actually running and how much is reserved. If the reason is still unclear, I raise the scheduler's verbosity or read its logs — it logs every Filter and Score decision — and for the weird ones I check the scheduler config itself, because a custom profile or a plugin can silently change the rules. The last step is reproducing it: the same pod spec against the same node labels, in staging. My line: start at the pod event, check the node's labels, taints, and allocatable, read the scheduler logs if it's still unclear — and reproduce the same spec in staging before changing production."

```bash
# Pod event -> node state -> scheduler logs, in that order.
kubectl describe pod <pod> | grep -A 8 Events
kubectl describe node <node> | grep -E "Taints|Allocatable|Allocated resources" -A 6
kubectl logs -n kube-system deploy/kube-scheduler -c kube-scheduler | grep <pod-name>
```

**Key Point:** "Start at the pod event, check the node's labels, taints, and allocatable, read the scheduler logs if it's still unclear — and reproduce the same spec in staging before changing production."

---

### Q14: Design walkthrough — schedule a latency-sensitive checkout service across three zones

**How to Answer:**

"I'd say I start with the non-negotiables: the checkout pods need guaranteed CPU, so I set requests equal to limits, and they need to survive a zone loss, so topologySpreadConstraints with maxSkew 1 across zones and DoNotSchedule. Then I add pod anti-affinity on hostname so two replicas never share a node, and a PriorityClass so a spike in batch jobs can never preempt checkout. The tricky part is the database — the checkout pod wants to sit near its primary, so I'd use pod affinity toward the database pods with a soft preference, not a hard rule, because a hard rule turns a database failover into a scheduling outage. And I'd keep one thing in mind throughout: every hard rule is a way for the service to go Pending, so hard rules are only for things that are genuinely unsafe to violate. My line: guaranteed CPU, spread across zones with maxSkew 1, anti-affinity on hostname, a PriorityClass that batch can't preempt — and the database affinity stays a soft preference, because a hard rule turns a failover into a Pending pod."

**Key Point:** "Guaranteed CPU, spread across zones with maxSkew 1, anti-affinity on hostname, a PriorityClass that batch can't preempt — and the database affinity stays a soft preference, because a hard rule turns a failover into a Pending pod."
