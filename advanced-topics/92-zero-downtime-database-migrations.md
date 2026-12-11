# Zero-Downtime Database Migrations & Schema Changes Interview Preparation Guide

*How to Answer Zero-Downtime Database Migration Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [The Core Idea](#the-core-idea)
2. [Locks, Backfills & Online Changes](#locks-backfills--online-changes)
3. [Rollout, Rollback & the Real World](#rollout-rollback--the-real-world)

---

## The Core Idea

### Q1: Why are database migrations the riskiest part of a deploy?

**How to Answer:**

"I'd say code deploys are easy to undo and data changes aren't, and that's the whole problem. Rolling back an app version takes a minute, but once a migration has dropped a column or rewritten ten million rows, there's no undo button — you're restoring from backup and losing writes. Migrations also touch the one component every service shares, so a bad one doesn't break one feature, it breaks everything at once. And unlike stateless app servers, the database can't just be replaced with a fresh copy. My line: deploys are reversible, migrations are commitments — that's why they get their own plan, their own review, and their own rollback story."

**Key Point:** "Deploys are reversible, migrations are commitments — that's why they get their own plan and rollback story."

---

### Q2: What is the expand–contract pattern?

**How to Answer:**

"I'd say it's splitting one breaking schema change into three safe steps so old and new code can run side by side. First you expand: add the new column or table without removing anything, so the old code ignores it. Then you migrate: deploy code that writes to both places and backfill the old rows into the new shape. Finally you contract: once nothing reads the old column, you drop it in a later release. Renaming a column the naive way breaks every running instance instantly; expand–contract never has a moment where code and schema disagree. My line: expand, migrate, contract — never rename or drop in the same release that introduces the replacement."

```sql
-- Expand: additive only, old code keeps working.
ALTER TABLE users ADD COLUMN full_name text;
-- Migrate: backfill + dual-write in app code (later release).
-- Contract: only after nothing reads `name` anymore.
-- ALTER TABLE users DROP COLUMN name;
```

**Key Point:** "Expand, migrate, contract — never rename or drop in the same release that introduces the replacement."

---

### Q3: Why must old and new code both work against the schema during a rollout?

**How to Answer:**

"I'd say because during any rolling deploy, both versions are live at the same time, sharing one database. If the new schema breaks the old code, every not-yet-upgraded instance starts erroring the moment the migration runs — and if you roll back, the old code comes back to a schema it can't read. So the rule is that every migration must be backward compatible with the previous release, and ideally forward compatible too. That's what lets you deploy, roll back, and canary without coordinating a flag day. My line: during a rollout, two code versions share one schema — the migration has to keep both of them alive, or the rollout itself becomes the outage."

**Key Point:** "During a rollout two code versions share one schema — the migration has to keep both alive."

---

### Q4: Where should migrations run in the pipeline — before, during, or after the deploy?

**How to Answer:**

"I'd say expand migrations run before the new code, and contract migrations run after it's fully live — never bundled blindly into app startup. Additive changes are safe to apply first because old code ignores them, then the new code rolls out and starts using them. Destructive cleanup waits until the new version has soaked in production and rollback is no longer likely. Running migrations on every app boot is the trap: ten instances race to migrate at once, and a failed migration becomes a crash loop. My line: expand before deploy, contract after soak, and run migrations as one explicit pipeline job — not as a side effect of starting the app."

```yaml
# One explicit job, once — not on every app boot.
migrate:
  steps:
    - run: ./migrate up --expand-only   # additive changes first
deploy:
  needs: [migrate]
```

**Key Point:** "Expand before deploy, contract after soak — one explicit pipeline job, not app startup."

---

## Locks, Backfills & Online Changes

### Q5: How does a simple ALTER TABLE take down a production database?

**How to Answer:**

"I'd say it's usually not the change itself, it's the lock it queues behind. Many DDL statements need an access-exclusive lock, and if a long-running transaction is holding the table, the ALTER waits — but worse, every new query behind it also queues up, so one stuck migration freezes the whole table. On a big table, some changes also rewrite every row, holding that lock for minutes or hours. The fix is knowing which operations are instant metadata changes in your database version and which ones rewrite. My line: a migration rarely kills production by being slow — it kills it by holding a lock that every other query has to queue behind."

```sql
-- Postgres: fail fast instead of queueing behind a long transaction.
SET lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN discount_cents int;
```

**Key Point:** "A migration kills production by holding a lock every other query queues behind — set a lock timeout."

---

### Q6: How do you add an index to a huge table without downtime?

**How to Answer:**

"I'd say you build it concurrently so writes keep flowing while the index is constructed. In Postgres that's CREATE INDEX CONCURRENTLY — it takes longer and can't run inside a transaction block, but it never blocks inserts or updates. The trade-off is it can fail and leave an invalid index behind, so you check for that and clean up before retrying. MySQL has its own online DDL modes with similar caveats, and tools like gh-ost or pt-online-schema-change exist for the changes the database can't do online natively. My line: build indexes concurrently, accept the slower build, and always check for a leftover invalid index before you retry."

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders (user_id);
-- If it fails, it leaves an INVALID index — drop it before retrying.
```

**Key Point:** "Build indexes concurrently and check for a leftover invalid index before retrying."

---

### Q7: How do you backfill millions of rows safely?

**How to Answer:**

"I'd say in small batches, throttled, and resumable — never one giant UPDATE. A single update of ten million rows holds locks, bloats the table with dead tuples, floods replication, and if it dies at 90% you start over. Instead I update a few thousand rows at a time by primary-key range, commit between batches, sleep briefly to let replicas catch up, and track progress so the job can resume. I also watch replication lag and pause the backfill if it climbs. My line: backfill in small committed batches with a throttle and a checkpoint — the goal is finishing without anyone noticing it ran."

```sql
-- One batch; repeat by id range, commit, sleep, check replica lag.
UPDATE users SET full_name = name
WHERE id BETWEEN 100001 AND 105000 AND full_name IS NULL;
```

**Key Point:** "Backfill in small committed batches with a throttle and a checkpoint, watching replica lag."

---

### Q8: What is dual-writing, and when do you need it?

**How to Answer:**

"I'd say dual-writing is when the app writes to both the old and new shape during the transition, so neither falls behind. You need it whenever there's a backfill window: while you're copying old rows, new writes are still arriving, and without dual-write they'd land only in the old column and get missed. The sequence is expand, start dual-writing, backfill, verify the two match, switch reads to the new shape, then stop writing the old one. The risk is the two writes disagreeing, so I make one of them the source of truth and reconcile with a check query. My line: dual-write covers the gap the backfill can't — new data keeps landing in both places until reads switch over."

**Key Point:** "Dual-write covers the gap the backfill can't — new data lands in both places until reads switch."

---

### Q9: How do you handle a column type change, like int to bigint, on a live table?

**How to Answer:**

"I'd say I almost never alter the type in place, because that usually rewrites the whole table under lock. Instead I treat it as expand–contract: add a new bigint column, dual-write both, backfill in batches, switch reads, then drop the old column later. Some databases and versions can do specific type changes as metadata-only or online operations, so I check the docs for my exact version before assuming. And if the table is small, honestly, a brief maintenance window beats a week of ceremony. My line: type changes are expand–contract in disguise — new column, dual-write, backfill, switch, drop — unless the table is small enough for a window."

**Key Point:** "Type changes are expand–contract in disguise — unless the table is small enough for a window."

---

## Rollout, Rollback & the Real World

### Q10: How do you roll back a migration that already ran?

**How to Answer:**

"I'd say the honest answer is you mostly don't — you roll forward with a fix. That's exactly why expand–contract exists: if the new code misbehaves, you roll back the code and the expanded schema just sits there harmlessly, because nothing was dropped yet. A true data rollback means restoring a backup and replaying or losing writes, which is a last resort, not a plan. So I write down-migrations for the expand steps, treat contract steps as one-way doors, and take a snapshot before anything destructive. My line: design so rollback means rolling back code, not data — the schema change should be harmless if you never use it."

**Key Point:** "Design so rollback means rolling back code, not data — the schema change stays harmless if unused."

---

### Q11: How do you test migrations before production?

**How to Answer:**

"I'd say against production-shaped data, because an empty staging table hides every real problem. A migration that's instant on a thousand rows can lock a table for an hour on fifty million, so I restore a recent snapshot or generate realistic volume and time the migration there. I also test the old code against the new schema and the new code against the old schema, since both combinations exist during rollout. And I rehearse the failure: kill the migration halfway and check the system recovers. My line: test on production volume, test both code–schema combinations, and rehearse killing it halfway — staging with ten rows proves nothing."

**Key Point:** "Test on production volume and both code–schema combinations — ten staging rows prove nothing."

---

### Q12: What migration tooling and guardrails do you put in CI?

**How to Answer:**

"I'd say versioned migration files in the repo, applied by one tool — Flyway, Liquibase, Atlas, or the framework's own — with a checksum so nobody edits a migration that already ran. In CI I lint for dangerous patterns: drops, renames, non-concurrent index builds, and statements that rewrite big tables, and those need explicit approval. Each migration gets reviewed like code, with the lock behaviour and estimated duration stated in the PR. I also keep migrations immutable once merged — you fix forward with a new file, never edit history. My line: migrations are code — versioned, checksummed, linted for dangerous patterns, and immutable once they've run anywhere."

```bash
# CI gate: flag the patterns that cause outages.
grep -RniE "DROP COLUMN|RENAME|CREATE INDEX(?! CONCURRENTLY)" migrations/ \
  && echo "Dangerous migration pattern — needs explicit approval"
```

**Key Point:** "Migrations are code — versioned, checksummed, linted for dangerous patterns, immutable once run."

---

### Q13: Walk me through renaming a column on a busy production table with zero downtime.

**How to Answer:**

"I'd say I never actually rename it — I walk the expand–contract path over a few releases. Release one adds the new column and dual-writes both, with reads still on the old column. Then a batched backfill copies history across, throttled, while I watch replication lag and run a mismatch query until it returns zero. Release two switches reads to the new column and keeps dual-writing, so rolling back is still just a code rollback. After a soak period with no issues, release three stops the old writes and drops the old column in a quiet window with a lock timeout set. My line: add, dual-write, backfill, verify zero mismatches, switch reads, soak, then drop — the rename never happens, and downtime never does either."

**Key Point:** "Add, dual-write, backfill, verify, switch reads, soak, drop — the rename never happens, and neither does downtime."
