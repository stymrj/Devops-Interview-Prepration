# etcd Operations in Production — Cheat Sheet

## The one-liner

etcd is Kubernetes' strongly consistent source of truth: keep quorum, keep fsync fast, keep the DB small, snapshot often, and change membership one learner at a time.

## Raft in 30 seconds

- One leader, rest followers; writes replicate from the leader.
- A write commits only after a majority (quorum) stores it.
- Leader dies → followers elect the member with the freshest log.
- No quorum → no writes; etcd picks consistency over availability.

## Member counts

| Members | Tolerates | Note |
|---|---|---|
| 1 | 0 failures | Dev only |
| 2 | 0 failures | Worse than 1 — never |
| 3 | 1 failure | Default choice |
| 5 | 2 failures | More replication latency per write |

## Disk and size rules

- Every commit fsyncs the WAL — slow disk = slow control plane.
- Fast local SSD / high-IOPS volume; avoid noisy shared storage.
- Default backend quota 2 GiB, practical ceiling ~8 GiB.
- Quota crossed → NOSPACE alarm → read-only. Alert on size early.
- Stuffing bulk data into etcd is a writer bug, not a quota problem.

## Compaction vs defrag

- Compaction: discard revisions older than a chosen revision.
- Defrag: rewrite the DB file, return space to disk; briefly blocks that member.
- Run auto-compaction continuously; defrag one member at a time, quiet window.

## Membership changes

1. Remove the dead member first.
2. Add the replacement as a **learner** (catches up, doesn't vote).
3. Promote once caught up.
4. Never wipe a data dir and restart with the same identity while still a member.

## Backup and restore

```bash
etcdctl snapshot save /backup/etcd-$(date +%F-%H%M).db
etcdctl snapshot status <file> --write-out=table
etcdctl snapshot restore <file> --data-dir=<new-dir> \
  --initial-cluster=<members> --initial-cluster-token=<new-token>
```

- Schedule snapshots, ship them off-node, fresh one before every upgrade.
- Restore = new cluster: new token, all members restored, API servers stopped.
- Data written after the snapshot is gone — say so upfront.
- Test restores; an untested backup is a hope.

## Watch these metrics

- Leader changes — frequent elections mean instability.
- WAL fsync + backend commit duration — disk is the usual culprit.
- DB size vs quota — NOSPACE freezes the control plane.
- Pending/failed proposals — writes backing up.
- Applied index lag between members.

## Incident first moves

```bash
etcdctl endpoint health --cluster
etcdctl endpoint status --cluster --write-out=table
etcdctl alarm list
etcdctl check perf
```

1. One sick member or the whole cluster?
2. Fsync latency and leader changes before anything else.
3. Look for a noisy writer hot-looping updates.
4. Restarting the leader forces an election; it rarely fixes the cause.

## Production checklist

- 3 members (5 only with a real two-failure requirement), odd numbers only.
- Stacked for simplicity; external etcd for isolation at scale.
- TLS on peer and client ports; only the API server should be a client.
- Snapshots scheduled, off-node, restore rehearsed.
- Alerts on DB size, leader changes and fsync latency — before users notice.
