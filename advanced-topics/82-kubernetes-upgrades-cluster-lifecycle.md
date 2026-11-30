# Kubernetes Upgrades & Cluster Lifecycle Management Interview Preparation Guide

*How to Answer Kubernetes Upgrade Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Upgrade Fundamentals](#upgrade-fundamentals)
2. [Control Plane & APIs](#control-plane--apis)
3. [Nodes & Workloads](#nodes--workloads)
4. [Testing, Rollback & Day-2](#testing-rollback--day-2)
5. [Upgrades in Production](#upgrades-in-production)

---

## Upgrade Fundamentals

### Q1: Why are Kubernetes upgrades scary, and what actually breaks?

**How to Answer:**

"I'd say upgrades are scary because a cluster is a moving system, not a single binary — the control plane, the nodes, the CNI, the CSI driver and every add-on all have to agree on a version at the same time. What actually breaks is rarely the upgrade itself: it's a removed API your old manifest still uses, an add-on that doesn't support the new version yet, or a node that never comes back after a reboot. The other classic is a workload that tolerated the old defaults and can't tolerate the new ones — a stricter admission default, a changed scheduler behaviour. My line: the upgrade is the easy part, the blast radius is the hard part — so I plan for what breaks around it, not just the version number."

**Key Point:** "Upgrades are scary because everything around the version has to agree — removed APIs, unsupported add-ons and changed defaults are what actually break."

---

### Q2: What is the version skew policy, and why does the upgrade order matter?

**How to Answer:**

"I'd explain it as the rule that keeps the pieces compatible: kubelet must not be newer than kube-apiserver, and it can lag by at most three minor versions. kube-controller-manager and kube-scheduler must not be newer than the apiserver and can lag by one. So the order is fixed — control plane first, then nodes, one minor version at a time, never skipping. The reason is the API contract: a new kubelet talking to an old apiserver can send fields the server doesn't understand, and an old kubelet against a new server can miss behaviour it depends on. My line: control plane first, nodes second, one minor at a time — the skew policy isn't a suggestion, it's the compatibility contract."

```bash
# Check the skew before you start — apiserver first, kubelets behind it.
kubectl version
# Server Version: v1.30.x   <- control plane
# Kubelet versions must be v1.30, v1.29, v1.28 or v1.27 — never v1.31.
kubectl get nodes -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion
```

**Key Point:** "Control plane first, nodes second, one minor version at a time — kubelet can lag the apiserver by three minors, never lead it."

---

### Q3: How do you plan a cluster upgrade — the steps from decision to done?

**How to Answer:**

"I'd start with the changelog, not the command. First I read the release notes for the target version — removed APIs, changed defaults, known issues — and check every add-on's compatibility matrix: CNI, CSI, ingress, cert-manager, the lot. Then I scan the cluster for deprecated APIs, snapshot etcd, and rehearse the whole upgrade in staging on a copy of the real workloads. The upgrade itself goes control plane, then nodes in batches, with a health check and a pause between each batch. And I never start without a written rollback: the exact commands, who decides, and what 'bad enough to roll back' means. My line: changelog, compatibility, scan, snapshot, rehearse, then upgrade in batches with a rollback already written down."

**Key Point:** "Plan in order — changelog and add-on compatibility, deprecated-API scan, etcd snapshot, staging rehearsal, then batched upgrade with a written rollback."

---

## Control Plane & APIs

### Q4: What happens to the control plane during an upgrade, and is there downtime?

**How to Answer:**

"I'd say the control plane upgrades one component at a time, and the workloads keep running through it — pods don't restart just because the apiserver changed version. The apiserver is usually the brief risky window: in a single-control-plane cluster it's down for a minute or two while the binary swaps, and kubectl and controllers just retry. In a proper HA setup with three control-plane nodes, you upgrade them one by one and the API stays up throughout. The thing people forget is etcd — the apiserver restart is harmless only because etcd still holds the state. My line: workloads don't notice a control-plane upgrade; the API might blink on a single node, and it shouldn't blink at all on an HA one."

**Key Point:** "Pods keep running through a control-plane upgrade — the API may blink briefly on a single node, and not at all on an HA control plane."

---

### Q5: Deprecated and removed APIs — how do you find them before they break you?

**How to Answer:**

"I'd never trust memory for this — I scan. The apiserver logs every request against a deprecated API, and the audit log shows exactly which client and which resource used it. Tools like Pluto scan your manifests and Helm charts and list every resource on a version that's going away. The trap is the client you forgot: an old CI job applying a manifest from a repo nobody owns, or an operator still creating a beta CRD. So I scan the manifests, then I check the audit log for real usage, and I fix the stragglers before the upgrade — not after the apiserver starts rejecting them. My line: scan the manifests, then trust the audit log over the scan, because the log shows what's actually being used."

```bash
# Find manifests still using an API version that the next release removes.
# Pluto flags them; the audit log confirms what's really in use.
pluto detect-files -d ./manifests
kubectl logs -n kube-system deployment/kube-apiserver | grep -i "deprecated"
```

**Key Point:** "Scan manifests with Pluto, then confirm with the audit log — the log shows what's actually used, and that's what will break."

---

### Q6: etcd — why is it the first thing you protect before an upgrade?

**How to Answer:**

"I'd say because etcd is the cluster's memory — every object, every secret, every piece of state lives there, and the control plane is stateless without it. If an upgrade corrupts etcd or a bad migration writes garbage, there is no 'recreate the cluster from Git' that recovers your secrets and runtime state. So before any upgrade I take a snapshot, copy it off the node, and verify it restores — a backup you've never restored is a hope, not a backup. The snapshot is also the rollback: if the control-plane upgrade goes wrong, I restore etcd and the old control plane comes back with the old state. My line: snapshot etcd, copy it off the node, prove the restore works — it's the only real rollback you have."

```bash
# Snapshot etcd before the upgrade, store it off the node, and verify it.
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-pre-upgrade-1.31.db
etcdctl snapshot status /backup/etcd-pre-upgrade-1.31.db
```

**Key Point:** "etcd is the cluster's memory — snapshot it, copy it off the node, prove the restore works, or you have no rollback."

---

## Nodes & Workloads

### Q7: How do you upgrade nodes without dropping traffic?

**How to Answer:**

"I'd do it one node at a time: cordon, drain, upgrade, uncordon, then watch before touching the next one. Cordon stops new pods scheduling there; drain evicts the running ones, respecting their disruption budgets, and waits for them to land somewhere healthy. The key is the batch size — one node at a time in production, never a whole node group at once, because a bad kubelet version on every node at the same time is an outage, not an upgrade. And I watch the golden signals after each node: error rate, latency, pod restarts — before I move on. My line: cordon, drain, upgrade, uncordon, watch — one node at a time, because a bad version on all nodes at once is an outage."

```bash
# One node at a time: cordon, drain (respects PDBs), upgrade, uncordon, watch.
kubectl cordon node-1
kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data --timeout=300s
# ... upgrade kubelet/kubeadm on node-1, reboot if the kernel needs it ...
kubectl uncordon node-1
kubectl get pods -A --field-selector spec.nodeName=node-1
```

**Key Point:** "Cordon, drain, upgrade, uncordon, watch — one node at a time, because a bad version everywhere at once is an outage, not an upgrade."

---

### Q8: What is a PodDisruptionBudget really doing, and when does it block you?

**How to Answer:**

"I'd say a PDB is a promise to the application: 'never voluntarily take down more than this many of my pods at once.' During a drain, the eviction API checks the budget — if evicting one more pod would breach it, the drain waits instead of killing the pod. That's exactly what you want for a three-replica service with minAvailable 2. But the same protection can block you: a single-replica Deployment with minAvailable 1 can never be drained, so the upgrade stalls forever on that node. The fix is to set the budget honestly — minAvailable 1 on a 3-replica app, and no PDB at all on a single replica you can afford to restart. My line: a PDB protects you from your own drain, and a wrong PDB is the most common reason a drain hangs."

```yaml
# Honest budget: 3 replicas, at least 2 up — the drain can take one at a time.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: checkout
```

**Key Point:** "A PDB caps voluntary disruptions during a drain — and a minAvailable equal to your replica count makes the drain hang forever."

---

### Q9: Node rotation vs in-place upgrade — which do you pick?

**How to Answer:**

"I'd pick rotation by default and in-place only when I have to. Rotation means new nodes join at the new version, old ones drain and terminate — nothing is ever half-upgraded, and a bad node just gets replaced instead of debugged. In-place upgrades are cheaper and keep the node identity, but they carry the risk of a node stuck mid-upgrade with a half-written kubelet. The one place in-place wins is stateful or specialised nodes — a GPU node or a node with local disks you can't just throw away. My line: rotate when you can, upgrade in place only when the node itself is special — and either way, never do a whole node group at once."

**Key Point:** "Rotate by default — new nodes at the new version, old ones drained away; in-place only for special nodes you can't throw away."

---

## Testing, Rollback & Day-2

### Q10: How do you test an upgrade before touching production?

**How to Answer:**

"I'd rehearse it end to end in staging, on a cluster that looks like production — same add-on versions, same admission policies, a copy of the real workloads. The rehearsal runs the exact upgrade commands, in order, and then runs the smoke suite: can pods schedule, do services resolve, does the ingress answer, do the dashboards show data. The part people skip is the workload test — deploy the real apps and run their health checks, because a cluster can look green while every app is broken. And I keep a staging cluster permanently one version ahead of production, so the next upgrade is never the first time I've seen the version. My line: same add-ons, same policies, real workloads, real smoke tests — a green cluster with broken apps is still a failed upgrade."

**Key Point:** "Rehearse with the real add-ons, real workloads and real smoke tests — and keep staging one version ahead so the next upgrade is never a first."

---

### Q11: When do you roll back, and what does rollback actually look like?

**How to Answer:**

"I'd decide the rollback triggers before the upgrade starts, not in the middle of it — apiserver won't come up, etcd is unhealthy, a critical add-on crashes in a loop, or error rates stay high after the first batch of nodes. Rollback is not 'downgrade the version' — for the control plane it means restoring the etcd snapshot and bringing the old binaries back, because a downgraded apiserver reading a newer etcd is not a supported state. For nodes it's simpler: rotate the new nodes out and the old ones back in. The hard truth is that a workload rollback is separate from a cluster rollback — if an app broke because of a removed API, restoring the cluster doesn't fix the manifest. My line: triggers decided in advance, control-plane rollback is an etcd restore, node rollback is rotation — and never downgrade an apiserver against newer etcd."

**Key Point:** "Decide rollback triggers in advance — control-plane rollback means restoring the etcd snapshot, never downgrading the apiserver against newer etcd."

---

### Q12: What breaks after the upgrade — certs, add-ons, CNI, CSI?

**How to Answer:**

"I'd check the day-2 list before I call the upgrade done. Certificates: the apiserver and etcd certs have expiry dates, and an upgrade is the moment a cert you forgot about finally expires. Add-ons: the CNI, CSI driver, ingress controller and cert-manager each have their own supported-version matrix, and one lagging behind can crash-loop after the control plane moves. Storage: a CSI driver that doesn't support the new version can leave volumes unattachable, which looks like an app problem until you check the driver logs. And admission: a new default or a changed webhook can start rejecting pods that were fine yesterday. My line: after the upgrade, check certs, add-on versions, CSI attachment and admission — the cluster being up is not the same as the platform working."

**Key Point:** "After the upgrade, verify certs, add-on support, CSI attachment and admission — a cluster that's up is not the same as a platform that works."

---

## Upgrades in Production

### Q13: Walk me through upgrading a production cluster end to end.

**How to Answer:**

"I'd start a week out: read the changelog, check every add-on's compatibility, scan for deprecated APIs and fix the stragglers, and rehearse the whole thing in staging with the real workloads. On the day, I snapshot etcd and copy it off the node, then upgrade the control plane one node at a time, checking apiserver health and etcd health between each. Then the nodes, one at a time — cordon, drain, upgrade, uncordon — watching error rate and latency after each, with the first node as a canary and a pause before the rest. After the last node I run the day-2 checks: certs, add-on versions, CSI, admission, and the smoke suite. And I keep the rollback ready the whole time: the snapshot, the old node images, and the triggers I decided in advance. My line: changelog and rehearsal a week out, etcd snapshot on the day, control plane then nodes one at a time, day-2 checks to close — and the rollback is written before the first command runs."

**Key Point:** "Rehearse a week out, snapshot etcd on the day, control plane then nodes one at a time with a canary, day-2 checks to close — rollback written before the first command."
