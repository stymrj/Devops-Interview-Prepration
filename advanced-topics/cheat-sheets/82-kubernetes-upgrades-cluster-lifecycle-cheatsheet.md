# Kubernetes Upgrades & Cluster Lifecycle Management — Cheat Sheet

## Why upgrades are scary

The upgrade is the easy part — the blast radius is the hard part. What breaks: a removed API your old manifest still uses, an add-on that doesn't support the new version, a node that never comes back, or a workload that can't tolerate a changed default.

## Version skew policy

| Component | Rule vs apiserver |
|---|---|
| kubelet | Must not be newer; can lag by up to 3 minor versions |
| kube-controller-manager, kube-scheduler | Must not be newer; can lag by up to 1 minor version |
| kube-proxy | Must not be newer than apiserver |

Upgrade order is fixed: control plane first, then nodes, one minor version at a time — never skip a minor.

## Plan before you upgrade

Changelog and add-on compatibility → deprecated-API scan → etcd snapshot → staging rehearsal → batched upgrade with a written rollback. Check every add-on's matrix: CNI, CSI, ingress, cert-manager.

## Control plane during upgrade

Pods keep running — the apiserver is not the workloads. Single control-plane node: API may blink for a minute or two. HA (3 nodes): upgrade one at a time, API stays up. etcd holds the state, so protect it first.

## Finding deprecated APIs

| Method | What it tells you |
|---|---|
| Pluto scan of manifests/Helm charts | Which files use a version going away |
| apiserver / audit logs | Which clients actually used the deprecated API |
| Fix before, not after | An apiserver that rejects the API is already too late |

Scan the manifests, then trust the audit log over the scan — the log shows what's actually used.

## etcd: the first thing you protect

etcd is the cluster's memory — every object, secret and piece of state. Before any upgrade: snapshot, copy it off the node, verify the restore. A backup you've never restored is a hope, not a backup. The snapshot is the control-plane rollback.

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-pre-upgrade.db
```

## Upgrading nodes without dropping traffic

Cordon → drain → upgrade → uncordon → watch, one node at a time. Drain respects PDBs; a bad kubelet on every node at once is an outage, not an upgrade. First node is the canary — watch error rate, latency and pod restarts before the next one.

## PodDisruptionBudget

A PDB is a promise: never voluntarily take down more than this many pods at once. The drain's eviction API checks it — if evicting would breach the budget, the drain waits.

| Setup | Result |
|---|---|
| 3 replicas, minAvailable 2 | Drain takes one pod at a time — correct |
| 1 replica, minAvailable 1 | Drain hangs forever — nothing can move |

Set the budget honestly, and don't put a PDB on a single replica you can afford to restart.

## Rotation vs in-place

| Node group | Pick | Why |
|---|---|---|
| Stateless / general | Rotate | New nodes at new version, old drained away — nothing half-upgraded |
| GPU / local-disk nodes | In-place | Node identity or local data can't be thrown away |
| Control plane | In-place, one at a time | Pets, not cattle — HA keeps the API up |

Never a whole node group at once, either way.

## Testing before production

Rehearse in staging with the same add-on versions, same admission policies, and a copy of the real workloads — then run the smoke suite (scheduling, DNS, ingress, dashboards, a real user flow). Keep staging permanently one version ahead. A green cluster with broken apps is a failed upgrade.

## Rollback, decided in advance

Triggers: apiserver won't come up, etcd unhealthy, a critical add-on crash-loops, or error rates stay high after the first node batch.

| What | How |
|---|---|
| Control plane | Restore the etcd snapshot, bring old binaries back |
| Nodes | Rotate new nodes out, old ones back in |
| Never | Downgrade the apiserver against newer etcd — unsupported |

Workload rollback is separate: if an app broke on a removed API, restoring the cluster doesn't fix the manifest.

## Day-2 checks that close the upgrade

Certs valid > 90 days · CNI healthy, cross-node traffic works · CSI attaches a test volume · ingress answers, cert-manager renews · admission webhooks responding · all Deployments at desired replicas · dashboards show data, alerts firing normally · staging moved one version ahead again.

## End-to-end, one line

Changelog and rehearsal a week out, etcd snapshot on the day, control plane then nodes one at a time with a canary, day-2 checks to close — rollback written before the first command runs.
