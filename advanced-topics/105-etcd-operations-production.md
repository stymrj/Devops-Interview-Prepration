# etcd Operations in Production Interview Preparation Guide

*How to Answer etcd Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. What etcd is and how Raft keeps it honest
2. Sizing, latency and the disk underneath
3. Day-2 operations: compaction, defrag and membership
4. Backup, restore and the 3 AM stories

---

## What etcd is and how Raft keeps it honest

### Q1: What is etcd, and why does Kubernetes depend on it so much?

**How to Answer:**

"etcd is a strongly consistent key-value store, and in Kubernetes it's the single source of truth for cluster state. Every Deployment, Secret and Pod record the API server serves actually lives in etcd. The API server is basically stateless — restart it and it rebuilds from etcd. So if etcd is down or corrupted, the control plane can't make changes, even though already-running pods keep running for a while."

**Key Point:** "etcd is the cluster's memory; the API server is just its front door."

---

### Q2: How does Raft consensus work in etcd, in simple words?

**How to Answer:**

"One member is the leader and the others are followers. Writes go to the leader, which appends them to its log and replicates them to followers. A write is committed only when a majority — a quorum — has stored it, and then the leader tells everyone to apply it. If the leader dies, the followers elect a new one from whoever has the most up-to-date log. That's why etcd never acknowledges a write it might lose."

**Key Point:** "A write counts only after a majority has it — that's the whole safety story."

---

### Q3: Why do people run 3 or 5 members, never 2 or 4?

**How to Answer:**

"Because quorum is majority, an even number buys you nothing. Two members need both alive, so one failure kills the cluster — same tolerance as one member, but with more moving parts. Three members tolerate one failure, five tolerate two. I default to three, and I only go to five when I genuinely need to survive two simultaneous losses, because every extra member also adds replication latency to each write."

**Key Point:** "Odd numbers only: 3 tolerates 1 failure, 5 tolerates 2."

---

### Q4: What happens when etcd loses quorum?

**How to Answer:**

"The cluster stops accepting writes and, by default, reads too — it would rather be unavailable than serve stale or split-brain data. In Kubernetes that means kubectl changes fail, controllers can't update status, and scheduling freezes, while existing pods keep running. My first move is checking which members are actually down versus just unreachable, because a network partition looks identical from one side. I never force a new cluster until I'm sure the other members are really gone."

**Key Point:** "No quorum, no writes — etcd chooses consistency over availability."

---

## Sizing, latency and the disk underneath

### Q5: Why is everyone so obsessed with etcd's disk?

**How to Answer:**

"Because every committed write is fsynced to the write-ahead log before it's acknowledged. If the disk is slow, that fsync latency sits directly on every Kubernetes write — creating pods, updating endpoints, renewing leases. On shared or throttled cloud volumes I've seen a healthy-looking cluster feel broken purely from disk latency. I give etcd fast local SSD or high-IOPS volumes, keep it off noisy shared storage, and watch the WAL fsync duration metric before I blame anything else."

```bash
etcdctl check perf
# looks at fsync and commit latency; slow disk shows up here first
```

**Key Point:** "etcd writes are only as fast as your fsync."

---

### Q6: How big can etcd get, and what happens at the limit?

**How to Answer:**

"etcd is built for small, critical state, not bulk data — the default backend quota is 2 GiB, and the practical ceiling is around 8 GiB. When the database crosses the quota, etcd raises a NOSPACE alarm and switches to read-only to protect itself. In Kubernetes that freezes the control plane, so I alert on database size well before the quota. If something is stuffing megabytes of objects or events into etcd, the fix is stopping that writer, not just raising the quota."

```bash
etcdctl alarm list
etcdctl endpoint status --write-out=table
```

**Key Point:** "Hit the quota and etcd goes read-only — alert on size early."

---

### Q7: Stacked etcd or external etcd — how do you choose?

**How to Answer:**

"Stacked means etcd runs on the same nodes as the control plane, which is what kubeadm sets up by default — simpler, fewer machines, fine for most clusters. External means dedicated nodes just for etcd, which isolates it from API server load and lets me size disks properly. The trade-off is cost and one more thing to operate. For small and medium clusters I stay stacked; for large or strict-availability setups, external earns its keep."

**Key Point:** "Stacked for simplicity, external for isolation at scale."

---

## Day-2 operations: compaction, defrag and membership

### Q8: What's the difference between compaction and defragmentation?

**How to Answer:**

"etcd keeps old revisions of every key, so compaction throws away history older than a chosen revision. But that only marks space as free inside the database file — the file itself doesn't shrink. Defragmentation rewrites the file and actually returns space to the disk. I run auto-compaction continuously so history doesn't pile up, and defrag one member at a time during a quiet window, because defrag briefly blocks that member."

```bash
etcdctl compact <revision>
etcdctl defrag --cluster   # still do members one by one in prod
```

**Key Point:** "Compaction frees space logically; defrag gives it back to the disk."

---

### Q9: How do you replace a dead etcd member safely?

**How to Answer:**

"One at a time, and never below quorum. First I remove the dead member from the cluster membership, then I add the replacement — ideally as a learner, which catches up on the log without voting, so it can't break quorum while it's behind. Once it's caught up, I promote it to a full voting member. The mistake to avoid is wiping a member's data directory and restarting it with the same identity while the cluster still thinks it's a member — that creates confusion Raft can't sort out for you."

```bash
etcdctl member remove <dead-member-id>
etcdctl member add <new-name> --learner --peer-urls=https://<ip>:2380
etcdctl member promote <new-member-id>
```

**Key Point:** "Remove, add as learner, let it catch up, then promote — one member at a time."

---

### Q10: Which etcd metrics do you actually watch?

**How to Answer:**

"Four things: leader changes, because frequent elections mean instability; WAL fsync and backend commit duration, because disk latency is the usual root cause; database size against quota, because NOSPACE freezes everything; and pending or failed proposals, because that shows writes backing up. I also keep an eye on applied index lag between members. If leader changes spike, I look at network and disk between members before touching any timeout settings."

**Key Point:** "Leader changes, fsync latency, DB size, proposal backlog — that's the dashboard."

---

## Backup, restore and the 3 AM stories

### Q11: How do you back up etcd, and how often?

**How to Answer:**

"I take snapshots with etcdctl snapshot save on a schedule and ship them off the node — a backup sitting on the same disk as etcd is decoration. Before every Kubernetes upgrade I take a fresh one, no exceptions. Then I actually verify snapshots, checking their status and occasionally restoring into a throwaway cluster, because an untested backup is just a hope. Frequency depends on how much cluster change I can afford to lose, but hourly snapshots are cheap insurance for most setups."

```bash
etcdctl snapshot save /backup/etcd-$(date +%F-%H%M).db
etcdctl snapshot status /backup/etcd-2026-12-26-2000.db --write-out=table
```

**Key Point:** "Snapshot on a schedule, store it elsewhere, and test the restore."

---

### Q12: Walk me through restoring etcd from a snapshot.

**How to Answer:**

"First I accept this is a new cluster, not a repair: restoring creates a fresh data directory with a new cluster token, and every member has to start from that restored state. I stop the API servers so nothing writes during the restore, restore the snapshot on each member with the correct initial-cluster settings, then start etcd and only then bring the API servers back. Anything created after the snapshot is gone, so I tell people that upfront. And I rehearse this in staging, because the first restore should never be during an incident."

```bash
etcdctl snapshot restore /backup/etcd.db \
  --data-dir=/var/lib/etcd-restored \
  --initial-cluster=<members> --initial-cluster-token=<new-token>
```

**Key Point:** "A restore is a new cluster — new token, all members, API servers stopped."

---

### Q13: The API server is slow and etcd looks busy. How do you triage it?

**How to Answer:**

"I check endpoint health and status first to see if it's one sick member or the whole cluster. Then I look at fsync latency and leader changes, because slow disk and flapping leadership explain most 'etcd is slow' reports. If one member is lagging, I check its disk and network rather than restarting things at random. I also look for a noisy writer — a controller hot-looping updates can hammer etcd with writes. Restarting the leader just forces an election; it rarely fixes the cause."

```bash
etcdctl endpoint health --cluster
etcdctl endpoint status --cluster --write-out=table
```

**Key Point:** "Health, fsync, leader changes, noisy writers — in that order, before any restart."
