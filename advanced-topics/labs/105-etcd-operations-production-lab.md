# etcd Operations in Production — Hands-On Lab

Nine drills that turn etcd answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker. Everything runs locally with throwaway containers — never practise member removal, defrag or restore on a production cluster.

```bash
docker network create etcd-lab
for i in 1 2 3; do
  docker run -d --name etcd$i --network etcd-lab \
    -e ETCD_NAME=etcd$i \
    quay.io/coreos/etcd:v3.5.21 \
    /usr/local/bin/etcd \
    --name etcd$i \
    --initial-advertise-peer-urls http://etcd$i:2380 \
    --listen-peer-urls http://0.0.0.0:2380 \
    --advertise-client-urls http://etcd$i:2379 \
    --listen-client-urls http://0.0.0.0:2379 \
    --initial-cluster etcd1=http://etcd1:2380,etcd2=http://etcd2:2380,etcd3=http://etcd3:2380 \
    --initial-cluster-state new
done
alias ectl='docker exec etcd1 etcdctl --endpoints=http://etcd1:2379,http://etcd2:2379,http://etcd3:2379'
```

---

## Exercise 1: Meet the cluster

**Goal:** See the members, the leader and quorum health (Q1–Q3).

**Steps:** List members and check endpoint status.

```bash
ectl member list --write-out=table
ectl endpoint status --cluster --write-out=table
ectl endpoint health --cluster
```

**You should see:** Three members, one marked as leader, all endpoints healthy.

**Why it matters:** This is the first command set you run in any etcd incident.

---

## Exercise 2: Write, read, and watch revisions

**Goal:** Feel how every write creates a new revision (Q2, Q8).

**Steps:** Put a key, update it, read old revisions back.

```bash
ectl put /app/config "v1"
ectl put /app/config "v2"
ectl get /app/config
ectl get /app/config --rev=2   # adjust to the revision from the first put
```

**You should see:** The current value is `v2`, but the older revision still returns `v1` until compaction.

**Why it matters:** Revision history is exactly what compaction later throws away.

---

## Exercise 3: Kill a member and keep writing

**Goal:** Prove 3 members tolerate one failure (Q3).

**Steps:** Stop one container, then write and read.

```bash
docker stop etcd3
ectl put /app/after-failure "still works"
ectl get /app/after-failure
ectl endpoint health --cluster
```

**You should see:** Writes succeed with two members; health shows etcd3 unhealthy.

**Why it matters:** Quorum is majority — two of three is enough.

---

## Exercise 4: Lose quorum on purpose

**Goal:** See etcd refuse writes without a majority (Q4).

**Steps:** Stop a second member and try to write with a short timeout.

```bash
docker stop etcd2
ectl --command-timeout=5s put /app/no-quorum "should fail"
docker start etcd2 etcd3
sleep 5
ectl endpoint health --cluster
```

**You should see:** The write times out or errors; after restarting members, health recovers and earlier data is intact.

**Why it matters:** etcd chooses consistency over availability — no quorum, no writes.

---

## Exercise 5: Take and verify a snapshot

**Goal:** Practise the backup you would ship off-node (Q11).

**Steps:** Save a snapshot inside etcd1 and check its status.

```bash
docker exec etcd1 etcdctl snapshot save /tmp/etcd-snapshot.db
docker exec etcd1 etcdctl snapshot status /tmp/etcd-snapshot.db --write-out=table
docker cp etcd1:/tmp/etcd-snapshot.db ./etcd-snapshot.db
```

**You should see:** Snapshot status with a hash, revision and total keys.

**Why it matters:** A verified snapshot is the difference between an incident and a rebuild.

---

## Exercise 6: Compact and defragment

**Goal:** Reclaim revision history, then shrink the file (Q8).

**Steps:** Generate some revisions, compact them, defrag one member.

```bash
for i in $(seq 1 50); do ectl put /app/churn "value-$i" >/dev/null; done
REV=$(ectl get /app/churn --write-out=json | grep -o '"revision":[0-9]*' | head -1 | cut -d: -f2)
ectl compact $REV
docker exec etcd1 etcdctl defrag --endpoints=http://etcd1:2379
ectl endpoint status --cluster --write-out=table
```

**You should see:** Compaction succeeds, old revisions are gone, and DB size in use drops after defrag.

**Why it matters:** Compaction frees logically; defrag returns space to disk — one member at a time.

---

## Exercise 7: Check disk performance

**Goal:** Run the built-in performance sanity check (Q5).

**Steps:** Run `check perf` against one member.

```bash
docker exec etcd1 etcdctl check perf --endpoints=http://etcd1:2379
```

**You should see:** Pass/fail lines for fsync and commit latency with rough percentiles.

**Why it matters:** Slow fsync is the most common hidden cause of a "slow control plane".

---

## Exercise 8: Replace a member with a learner

**Goal:** Practise the safe membership change (Q9).

**Steps:** Remove etcd3, add it back as a learner, then promote it. Restart the container with a fresh data directory in between if it refuses to rejoin.

```bash
ectl member list
ectl member remove <etcd3-member-id>
ectl member add etcd3 --learner --peer-urls=http://etcd3:2380
# restart etcd3 with the printed ETCD_INITIAL_CLUSTER settings, then:
ectl member promote <etcd3-member-id>
ectl endpoint health --cluster
```

**You should see:** The learner catches up without voting, promotion succeeds, and all three members are healthy.

**Why it matters:** Learner-first replacement never risks quorum while a member is behind.

---

## Exercise 9: Restore a snapshot into a fresh cluster

**Goal:** Rehearse the full restore path before you need it (Q12).

**Steps:** Restore the Exercise 5 snapshot into a new single-node container with a new token.

```bash
docker run -d --name etcd-restored --network etcd-lab \
  -v "$PWD/etcd-snapshot.db:/tmp/etcd-snapshot.db" \
  quay.io/coreos/etcd:v3.5.21 \
  sh -c 'etcdctl snapshot restore /tmp/etcd-snapshot.db \
    --data-dir=/tmp/restored.etcd \
    --initial-cluster=restored=http://etcd-restored:2380 \
    --initial-cluster-token=restored-token \
    --initial-advertise-peer-urls=http://etcd-restored:2380 && \
    /usr/local/bin/etcd --name restored \
    --data-dir=/tmp/restored.etcd \
    --initial-cluster restored=http://etcd-restored:2380 \
    --initial-cluster-token restored-token \
    --initial-cluster-state new \
    --listen-client-urls http://0.0.0.0:2379 \
    --advertise-client-urls http://etcd-restored:2379 \
    --listen-peer-urls http://0.0.0.0:2380 \
    --initial-advertise-peer-urls http://etcd-restored:2380'
sleep 5
docker exec etcd-restored etcdctl get /app/config
```

**You should see:** The restored member serves the keys from snapshot time — anything written after the snapshot is absent.

**Why it matters:** A restore is a new cluster; rehearsing it makes the real one boring.

---

## Cleanup

```bash
docker rm -f etcd1 etcd2 etcd3 etcd-restored
docker network rm etcd-lab
rm -f etcd-snapshot.db
```
