# Kubernetes Upgrades & Cluster Lifecycle Management — Hands-On Lab

Nine drills that turn upgrade answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Check version skew on a cluster

**Goal:** Prove whether a cluster's kubelets are within the supported skew of the apiserver — before any upgrade is planned.

**Steps:**

```bash
mkdir -p k8s-upgrade-lab && cd k8s-upgrade-lab
python3 - <<'PY'
# Simulated cluster versions: apiserver 1.30, kubelets on mixed versions.
apiserver = (1, 30)
kubelets = {"node-1": (1, 30), "node-2": (1, 29), "node-3": (1, 28), "node-4": (1, 31)}
print(f"apiserver: v{apiserver[0]}.{apiserver[1]}")
for node, v in kubelets.items():
    ahead = (v[0], v[1]) > apiserver
    lag = (apiserver[1] - v[1]) if v[0] == apiserver[0] else 99
    status = "FAIL: kubelet newer than apiserver" if ahead else \
             ("FAIL: lags by more than 3 minors" if lag > 3 else "OK")
    print(f"  {node}: kubelet v{v[0]}.{v[1]} -> {status}")
PY
cd ..
```

**Expected output:** node-1, node-2 and node-3 OK; node-4 FAILS — a kubelet newer than the apiserver breaks the skew contract.

**Why it matters:** This is Q2 made concrete — the skew policy is a compatibility contract, and one node ahead of the control plane is an upgrade that must not happen.

---

## Exercise 2: Find deprecated APIs in your manifests before they break you

**Goal:** A scan that lists every manifest using an API version the next release removes — the way Pluto does it.

**Steps:**

```bash
cat > scan-deprecated.py <<'EOF'
# Tiny Pluto-style scan: flag manifests on API versions removed in the next release.
import re
REMOVED = {("extensions", "v1beta1"), ("apps", "v1beta1"), ("networking.k8s.io", "v1beta1")}
manifests = {
    "deploy.yaml": "apiVersion: apps/v1\nkind: Deployment\n",
    "old-ingress.yaml": "apiVersion: networking.k8s.io/v1beta1\nkind: Ingress\n",
    "legacy.yaml": "apiVersion: extensions/v1beta1\nkind: Deployment\n",
}
for name, text in manifests.items():
    m = re.search(r"apiVersion:\s*(\S+)/(\S+)", text)
    if m and (m.group(1), m.group(2)) in REMOVED:
        print(f"REMOVE BEFORE UPGRADE: {name} uses {m.group(1)}/{m.group(2)}")
    else:
        print(f"OK: {name}")
EOF
python3 scan-deprecated.py
```

**Expected output:** `deploy.yaml` OK; `old-ingress.yaml` and `legacy.yaml` flagged for removal before the upgrade.

**Why it matters:** This is Q5 — the scan finds what will break, and the audit log (not the scan) confirms what's actually in use.

---

## Exercise 3: Snapshot etcd and prove the restore works

**Goal:** A backup script that snapshots etcd, copies it off the node, and verifies the snapshot — because a backup you've never restored is a hope.

**Steps:**

```bash
cat > etcd-backup.sh <<'EOF'
#!/bin/bash
# Pre-upgrade etcd snapshot: save, copy off the node, verify.
set -euo pipefail
SNAP="/backup/etcd-pre-upgrade-$(date +%F).db"
echo "1. snapshot -> $SNAP"
echo "   (real command: etcdctl snapshot save $SNAP)"
echo "2. copy off the node -> s3://cluster-backups/$(basename $SNAP)"
echo "   (real command: aws s3 cp $SNAP s3://cluster-backups/)"
echo "3. verify the snapshot is restorable"
echo "   (real command: etcdctl snapshot status $SNAP)"
echo "OK: snapshot saved, copied off-node, verified — rollback is real now"
EOF
bash etcd-backup.sh
```

**Expected output:** All three steps printed — save, off-node copy, verify — ending with "rollback is real now".

**Why it matters:** This is Q6 made concrete — etcd is the cluster's memory, and the snapshot is the only real control-plane rollback.

---

## Exercise 4: Drain a node safely, one step at a time

**Goal:** The exact cordon → drain → upgrade → uncordon sequence, with the checks between steps.

**Steps:**

```bash
cat > node-upgrade-runbook.md <<'EOF'
# Node upgrade runbook — one node at a time
1. kubectl cordon node-1            # stop new pods scheduling here
2. kubectl get pods -A -o wide | grep node-1   # see what lives there
3. kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data --timeout=300s
   # drain respects PDBs — if it hangs, check the budget (Exercise 5), don't force it
4. Upgrade kubelet + kubeadm on node-1, reboot if the kernel needs it
5. kubectl uncordon node-1
6. kubectl get nodes node-1         # Ready, new version
7. Watch golden signals 10 min: error rate, latency, pod restarts
8. Only then move to node-2. First node is the canary.
EOF
cat node-upgrade-runbook.md
```

**Expected output:** A runbook where every step has its check — and step 8 makes the first node the canary.

**Why it matters:** This is Q7 — cordon, drain, upgrade, uncordon, watch, one node at a time, because a bad version everywhere at once is an outage.

---

## Exercise 5: Write a PDB and watch it block a bad drain

**Goal:** Show a PodDisruptionBudget protecting a service — and a wrong one hanging a drain forever.

**Steps:**

```bash
python3 - <<'PY'
# Simulate a drain against two PDBs: an honest one and a wrong one.
def drain(replicas, min_available, node_pods):
    # Evictions allowed while (replicas - evicted) >= min_available
    evictable = replicas - min_available
    if evictable <= 0:
        return f"BLOCKED: drain hangs — minAvailable {min_available} = replicas {replicas}, nothing can move"
    return f"OK: drain can evict {evictable} pod(s) at a time, {min_available} stay up"
print("checkout (3 replicas, minAvailable 2):", drain(3, 2, 3))
print("legacy-api (1 replica, minAvailable 1):", drain(1, 1, 1))
print("-> the single-replica service needs no PDB at all, or a maxUnavailable instead")
PY
```

**Expected output:** The 3-replica service drains one pod at a time; the single-replica service with minAvailable 1 blocks the drain forever.

**Why it matters:** This is Q8 — a PDB protects you from your own drain, and a wrong PDB is the most common reason a drain hangs.

---

## Exercise 6: Decide rotation vs in-place for each node group

**Goal:** A decision table that picks the upgrade strategy per node group — not one answer for the whole cluster.

**Steps:**

```bash
cat > node-strategy.md <<'EOF'
# Upgrade strategy per node group
| Node group | Strategy | Why |
|------------|----------|-----|
| general (stateless apps) | Rotate | New nodes at new version, old ones drained away — nothing half-upgraded |
| gpu (ML workloads) | In-place | GPU nodes are scarce and slow to provision; identity matters |
| local-ssd (stateful, local disks) | In-place | Data lives on the node — you can't throw it away |
| spot (cheap, replaceable) | Rotate | Spot nodes are disposable by design |
| control-plane | In-place, one at a time | Control-plane nodes are pets, not cattle — and HA keeps the API up |
| Rule | Never a whole group at once | One node (or a small batch) first, watch, then continue |
EOF
cat node-strategy.md
```

**Expected output:** A table where stateless groups rotate, special nodes upgrade in place, and no group ever upgrades all at once.

**Why it matters:** This is Q9 — rotate when you can, upgrade in place only when the node itself is special.

---

## Exercise 7: Rehearse the upgrade in staging with real workloads

**Goal:** A rehearsal checklist that runs the exact upgrade commands against staging — with the real apps and the real smoke tests.

**Steps:**

```bash
cat > staging-rehearsal.md <<'EOF'
# Staging rehearsal — same commands, same add-ons, real workloads
Pre-flight:
- Staging is one version ahead of prod already (permanent rule)
- Same CNI, CSI, ingress, cert-manager versions as prod
- A copy of the real workloads is deployed, not hello-world
Rehearsal:
1. Snapshot etcd (Exercise 3) — same commands as prod
2. Upgrade control plane one node at a time
3. Upgrade nodes one at a time (Exercise 4 runbook)
4. Run the smoke suite: pods schedule, services resolve, ingress answers,
   dashboards show data, a real checkout flow completes
Pass criteria: every smoke test green AND every app health check green.
A green cluster with broken apps is a failed rehearsal — fix it, re-run.
EOF
cat staging-rehearsal.md
```

**Expected output:** A rehearsal that tests the apps, not just the cluster — with a pass rule that counts app health, not cluster health.

**Why it matters:** This is Q10 — a green cluster with broken apps is still a failed upgrade, so the rehearsal has to test the apps.

---

## Exercise 8: Write the rollback decision before the upgrade

**Goal:** A rollback card with triggers decided in advance — so nobody debates mid-incident whether to roll back.

**Steps:**

```bash
cat > rollback-card.md <<'EOF'
# Rollback card — decided BEFORE the upgrade, not during it
Triggers (any one = roll back):
- apiserver won't come up on the upgraded control-plane node after 10 min
- etcd unhealthy or quorum lost
- a critical add-on (CNI/CSI/ingress) crash-loops after the upgrade
- error rate or p99 latency stays elevated 15 min after the first node batch
Control-plane rollback:
- Restore the etcd snapshot (Exercise 3) and bring the old binaries back
- NEVER downgrade the apiserver against newer etcd — unsupported state
Node rollback:
- Rotate the new nodes out, old nodes back in (Exercise 6)
Workload rollback is separate:
- If an app broke on a removed API, restoring the cluster doesn't fix the manifest
EOF
cat rollback-card.md
```

**Expected output:** A card with triggers, two rollback paths, and the warning that workload rollback is a separate job.

**Why it matters:** This is Q11 — triggers decided in advance, control-plane rollback is an etcd restore, and a downgraded apiserver against newer etcd is unsupported.

---

## Exercise 9: Run the day-2 checks that close the upgrade

**Goal:** A post-upgrade checklist that proves the platform works — not just that the cluster is up.

**Steps:**

```bash
cat > day2-checklist.md <<'EOF'
# Day-2 checks — run after the last node, before calling the upgrade done
[ ] kubectl version — apiserver and every kubelet on the target version
[ ] etcd healthy, all members, no quorum warnings
[ ] Certificates: apiserver + etcd certs valid for > 90 days
[ ] CNI pods healthy, pod-to-pod traffic works across nodes
[ ] CSI driver healthy — a test volume attaches and mounts
[ ] Ingress answers, cert-manager renews a test cert
[ ] Admission webhooks responding — a test pod is admitted, not rejected
[ ] All Deployments at desired replicas, no CrashLoopBackOff
[ ] Dashboards show data; alerts firing normally (not silenced)
[ ] Staging is now one version ahead of prod again (move the goalpost)
EOF
cat day2-checklist.md
```

**Expected output:** Ten checks, each naming the thing that proves the platform works — certs, CNI, CSI, admission, and the apps.

**Why it matters:** This is Q12 made concrete — the cluster being up is not the same as the platform working, and the checklist is what closes the upgrade.
