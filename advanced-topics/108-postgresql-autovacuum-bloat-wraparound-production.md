# PostgreSQL Autovacuum, Bloat & Transaction ID Wraparound in Production Interview Preparation Guide

*How to Answer PostgreSQL Autovacuum and Bloat Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why dead tuples exist at all
2. How autovacuum decides what to clean
3. Bloat, wraparound and the 2 a.m. pages
4. Operating it without hurting production

---

## Why dead tuples exist at all

### Q1: Why does PostgreSQL keep old versions of rows?

**How to Answer:**

"Because of MVCC — when I update a row, Postgres writes a new version and marks the old one dead instead of overwriting it in place. That way a transaction that started earlier can still read its consistent snapshot without locking writers. The cost is garbage: dead tuples pile up until something removes them. That something is VACUUM, and in production it's almost always autovacuum doing it for me."

**Key Point:** "Updates create dead tuples by design; vacuum is the garbage collector."

---

### Q2: What does VACUUM actually do, and what does it not do?

**How to Answer:**

"Plain VACUUM removes dead tuples and marks the space reusable inside the table, and it also updates the visibility map and freezes old transaction IDs. It doesn't shrink the file on disk or return space to the operating system in most cases. It also doesn't rebuild indexes — it cleans dead index entries, but a bloated index stays bloated. If I expect the table file to get smaller after VACUUM, I'll be disappointed."

```sql
VACUUM (VERBOSE, ANALYZE) orders;
```

**Key Point:** "VACUUM makes space reusable inside the table; it rarely shrinks the file."

---

### Q3: VACUUM vs VACUUM FULL vs ANALYZE — what's the difference?

**How to Answer:**

"VACUUM is the routine cleanup and it runs alongside normal traffic with only a light lock. VACUUM FULL rewrites the whole table into a new file, which does reclaim disk space, but it takes an exclusive lock and blocks everything. ANALYZE is separate — it refreshes planner statistics so queries pick good plans, and it doesn't remove dead tuples at all. In production I lean on autovacuum plus ANALYZE, and VACUUM FULL is a planned maintenance-window tool, not a reflex."

**Key Point:** "VACUUM cleans, VACUUM FULL rewrites and locks, ANALYZE only updates statistics."

---

## How autovacuum decides what to clean

### Q4: How does autovacuum decide a table needs vacuuming?

**How to Answer:**

"It wakes up periodically and checks each table's dead-tuple count against a threshold: a base number plus a fraction of the live rows. The defaults are a scale factor of 0.2, so roughly twenty percent dead, plus fifty rows. That default is fine for small tables but far too lazy for a huge table, where twenty percent is millions of dead rows. So on big, busy tables I lower the scale factor per table instead of changing it globally."

```sql
ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.02);
```

**Key Point:** "The 20% default is too lazy for big tables — tune the scale factor per table."

---

### Q5: Why is autovacuum running but never finishing?

**How to Answer:**

"Usually one of three reasons: a long-running transaction is holding an old snapshot, so vacuum can't remove tuples that transaction might still see. Or cost-based throttling is deliberately slowing it down to protect foreground queries. Or the table is simply huge and one worker can't keep up with the churn. My first checks are the oldest transaction age and whether vacuum is being cancelled by lock conflicts."

```sql
SELECT pid, now() - xact_start AS age, state, query
FROM pg_stat_activity WHERE xact_start IS NOT NULL ORDER BY age DESC;
```

**Key Point:** "A stuck vacuum usually means an old snapshot is pinning dead tuples."

---

### Q6: What is the visibility map and why should I care?

**How to Answer:**

"It's a bitmap that records which pages contain only tuples visible to everyone. When a page is all-visible, an index-only scan can skip visiting the heap entirely, which is a big performance win. VACUUM is what sets those bits, so if autovacuum falls behind, index-only scans quietly get slower. It's one more reason vacuum lag shows up as a query problem, not a vacuum problem."

**Key Point:** "Vacuum lag silently kills index-only scan performance via the visibility map."

---

## Bloat, wraparound and the 2 a.m. pages

### Q7: What is table bloat and how do you detect it?

**How to Answer:**

"Bloat is dead space inside a table or index that isn't being reused — the file is much bigger than the live data needs. It happens when updates outpace vacuum, or when a long transaction blocks cleanup for hours. I estimate it from pg_stat_user_tables dead-tuple counts and table size versus expected size, and I watch the trend rather than one snapshot. A table that keeps growing while row count stays flat is bloating."

```sql
SELECT relname, n_live_tup, n_dead_tup,
       pg_size_pretty(pg_total_relation_size(relid)) AS total
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;
```

**Key Point:** "Growing file, flat row count — that's bloat until proven otherwise."

---

### Q8: How do you fix a bloated table without downtime?

**How to Answer:**

"First I fix the cause, because rebuilding a table while the leak continues just buys a few days. For the table itself, tools like pg_repack rebuild it online using triggers, with only a brief lock at the end. For indexes, CREATE INDEX CONCURRENTLY plus dropping the old one does the same trick. VACUUM FULL is my last resort because of the exclusive lock, and I schedule it, never improvise it."

```sql
CREATE INDEX CONCURRENTLY orders_new_idx ON orders (created_at);
-- verify, then DROP INDEX CONCURRENTLY orders_old_idx;
```

**Key Point:** "Fix the cause first, then rebuild online with pg_repack or concurrent indexes."

---

### Q9: What is transaction ID wraparound, in plain words?

**How to Answer:**

"Every transaction gets a 32-bit ID, and comparisons are done in a circular space, so an ID about two billion transactions old starts looking like it's from the future. If old rows aren't frozen in time, they can suddenly appear invisible and the database protects itself by refusing new transactions. That's the famous wraparound shutdown, and it's completely preventable. Freezing marks old tuples as visible to everyone, forever, which is part of what vacuum does."

**Key Point:** "Wraparound is a 32-bit counter problem that freezing prevents."

---

### Q10: How do you monitor wraparound risk?

**How to Answer:**

"I watch the age of each database and table — how many transactions since the oldest unfrozen ID — and alert well before the autovacuum freeze thresholds. The setting autovacuum_freeze_max_age defaults to 200 million, and anti-wraparound vacuum forces itself even if autovacuum is disabled for a table. My alert fires on age trending up with no successful vacuum, not on the emergency itself. By the time Postgres is warning in logs, I've already missed my chance to be calm about it."

```sql
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
```

**Key Point:** "Alert on transaction age trend, not on the wraparound warning."

---

## Operating it without hurting production

### Q11: How do you tune autovacuum for a write-heavy workload?

**How to Answer:**

"I start per table: lower scale factors on big hot tables, and sometimes more workers if many tables churn at once. Then I look at cost delay — the default throttling can make vacuum so polite it never catches up, so I raise the cost limit for the busiest tables. I change one knob at a time and watch dead tuples and IO together. The goal isn't maximum vacuum speed, it's vacuum finishing comfortably ahead of churn."

```sql
ALTER TABLE events SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_cost_limit = 2000
);
```

**Key Point:** "Tune per table, one knob at a time, and watch IO while you do it."

---

### Q12: A long-running report query is blocking vacuum. What do you do?

**How to Answer:**

"I find the oldest snapshot first, because that's the real blocker, and I check whether it's an idle-in-transaction session someone forgot. Idle-in-transaction is the classic culprit — an app opened a transaction, did nothing, and pinned the horizon for hours. Short term, I coordinate with the owner and terminate it if needed; long term, I set idle_in_transaction_session_timeout so it can't recur silently. Reports that genuinely run long belong on a replica."

```sql
SHOW idle_in_transaction_session_timeout;
```

**Key Point:** "Idle-in-transaction sessions are the silent vacuum killers — time them out."

---

### Q13: What metrics do you dashboard for vacuum health?

**How to Answer:**

"Dead tuples per table, time since last autovacuum per table, oldest transaction age, and database transaction age for wraparound. I also track table size growth against row count, which is my bloat early warning. If last-autovacuum age climbs while dead tuples climb, I know autovacuum is losing before users feel it. Everything else — slow queries, disk pressure — is a downstream symptom of those four numbers."

**Key Point:** "Dead tuples, last vacuum age, oldest snapshot, transaction age — that's the dashboard."

---

### Q14: Tell me about a vacuum-related incident you'd expect in an interview.

**How to Answer:**

"The classic story: a bulk update job ran overnight, autovacuum's default threshold meant the big table waited too long, and by morning queries were scanning bloated pages and disk was filling. The fix wasn't one magic command — it was lowering the scale factor on that table, killing a forgotten idle transaction, and rebuilding the worst index concurrently. Then the follow-up that actually matters: alerts on dead tuples and vacuum age so the next one pages me early. Interviewers want to hear the prevention, not just the rescue."

**Key Point:** "Rescue gets you through the night; alerting stops the sequel."
