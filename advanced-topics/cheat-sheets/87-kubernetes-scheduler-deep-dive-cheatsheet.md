# Kubernetes Scheduler Deep Dive — Cheat Sheet

## The scheduling cycle

| Step | What happens |
|---|---|
| Watch | Scheduler watches the API server for pods with empty `nodeName` |
| Queue | Pod enters the scheduling queue (QueueSort orders it) |
| Filter | Nodes that can't run the pod are thrown out (resources, labels, taints, ports, volumes) |
| Score | Surviving nodes get points (spread, image locality, least-allocated) |
| Bind | Highest score wins; scheduler writes the binding to the API server |
| Start | Kubelet on the chosen node sees the binding and starts the pod |

## Scheduling framework extension points

| Extension point | Job |
|---|---|
| QueueSort | Order pods waiting in the queue |
| PreFilter | Precompute data the Filter step needs |
| Filter | Reject nodes that can't run the pod |
| PostFilter | React when no node passed Filter (e.g. trigger preemption) |
| PreScore | Precompute data the Score step needs |
| Score | Give each surviving node points |
| NormalizeScore | Normalise scores to 0–100 before summing |
| Reserve | Reserve resources on the chosen node |
| Permit | Approve, delay, or reject the binding |
| PreBind | Work that must happen before binding |
| Bind | Write the pod-to-node binding |
| PostBind | Cleanup after binding |

## Built-in plugins you'll be asked about

| Plugin | Does |
|---|---|
| NodeResourcesFit | Requests fit the node's allocatable CPU/memory |
| NodeAffinity | Node affinity / nodeSelector rules match |
| TaintToleration | Pod tolerates the node's taints |
| PodTopologySpread | Spread constraints are satisfiable |
| InterPodAffinity | Pod affinity / anti-affinity rules match |
| NodePorts | Requested host ports are free |
| VolumeBinding | PVC can bind on that node |
| ImageLocality | Prefer nodes that already have the image |

## Placement controls at a glance

| Control | Answers | Hard / Soft |
|---|---|---|
| `nodeSelector` | Which node (simple label match) | Hard |
| Node affinity `requiredDuringScheduling` | Which node (rich operators) | Hard |
| Node affinity `preferredDuringScheduling` | Which node, with weight 1–100 | Soft |
| Pod affinity | Which pods to sit near | Hard or soft |
| Pod anti-affinity | Which pods to stay away from | Hard or soft |
| Taints + tolerations | Which nodes refuse which pods | Hard (`NoSchedule`/`NoExecute`) or soft (`PreferNoSchedule`) |
| Topology spread constraints | How evenly across zones/nodes | Hard (`DoNotSchedule`) or soft (`ScheduleAnyway`) |

## Taint effects

| Effect | Meaning |
|---|---|
| `NoSchedule` | No new pods without a matching toleration |
| `PreferNoSchedule` | Scheduler avoids the node, but will use it if it must |
| `NoExecute` | Evicts running pods without a matching toleration (honours `tolerationSeconds`) |

## Topology spread constraint fields

| Field | Meaning |
|---|---|
| `maxSkew` | Max allowed difference in pod count between domains |
| `topologyKey` | The domain: `kubernetes.io/hostname`, `topology.kubernetes.io/zone` |
| `whenUnsatisfiable` | `DoNotSchedule` (pod waits) or `ScheduleAnyway` (place it, log skew) |
| `labelSelector` | Which pods count toward the spread |
| `minDomains` | Treat the spread as if at least this many domains exist |

## Preemption

| Item | Detail |
|---|---|
| Source of priority | `PriorityClass` (`value`, higher wins) |
| Default policy | `PreemptLowerPriority` — a higher-priority pod evicts lower ones |
| Opt out | `preemptionPolicy: Never` on the PriorityClass |
| Protected | Pods covered by a PodDisruptionBudget are avoided as victims |
| Victim order | Lowest priority first; among equals, the scheduler prefers victims whose removal frees the most |

## Requests, limits, and eviction order

| QoS class | Requests/limits | Evicted |
|---|---|---|
| Guaranteed | Requests == limits for every container | Last |
| Burstable | Requests set, limits higher or unset | Middle |
| BestEffort | No requests or limits | First |

Scheduling uses **requests** against node **allocatable**. The kubelet evicts on **pressure** (MemoryPressure, DiskPressure, PIDPressure).

## Debugging a scheduling decision

```bash
# 1. The pod event — the exact reason, in plain text.
kubectl describe pod <pod> | grep -A 6 Events
# 2. Node labels, taints, and allocatable.
kubectl get nodes --show-labels
kubectl describe node <node> | grep -E "Taints|Allocatable" -A 6
# 3. What's actually running on the node.
kubectl describe node <node> | grep -A 20 "Non-terminated Pods"
# 4. Scheduler logs (control-plane namespace varies by install).
kubectl logs -n kube-system deploy/kube-scheduler | grep <pod-name>
# 5. Which scheduler profile decided it.
kubectl get pod <pod> -o jsonpath='{.spec.schedulerName}'
```

## Common Pending messages, decoded

| Message | Real cause |
|---|---|
| `Insufficient cpu` / `Insufficient memory` | Requests exceed every node's allocatable |
| `didn't match Pod's node affinity/selector` | No node has the required label |
| `node(s) had taint` | A taint blocks the pod and it has no toleration |
| `didn't match pod affinity/anti-affinity` | Anti-affinity leaves no node free |
| `pod has unbound immediate PersistentVolumeClaims` | PVC can't bind (storage class, zone, capacity) |
| `node(s) had untolerated taint {node.kubernetes.io/not-ready}` | Node is NotReady — the pod waits for recovery |

## Hard rules, soft rules — the interview line

> Every hard rule is a way for a pod to go Pending. Hard rules are only for things genuinely unsafe to violate — everything else is a preference with a weight.
