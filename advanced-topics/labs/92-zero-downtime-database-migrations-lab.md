# Zero-Downtime Database Migrations & Schema Changes — Hands-On Lab

Nine drills that turn migration answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker and a scratch Postgres you can break safely. Nothing here touches production — seed fake data only.

```bash
docker run -d --name mig-lab -e POSTGRES_PASSWORD=lab -p 5433:5432 postgres:16
docker exec -it mig-lab psql -U postgres
```

---

## Exercise 1: Watch an ALTER queue behind a long transaction

**Goal:** See the lock queue from Q5 with your own eyes.

**Steps:**

```sql
CREATE TABLE orders (id serial PRIMARY KEY, total int);
INSERT INTO orders (total) SELECT 100 FROM generate_series(1, 100000);
-- Session A: hold a lock.
BEGIN; SELECT * FROM orders LIMIT 1 FOR UPDATE;
-- Session B (second psql): this ALTER will hang.
ALTER TABLE orders ADD COLUMN discount_cents int;
-- Session C: even a plain SELECT now queues behind the ALTER.
SELECT count(*) FROM orders;
```

**What you should see:** Session B blocks, and session C blocks behind it — one waiting DDL freezes the table for everyone.

**Why it matters:** This is the exact outage shape in Q5; describing it from experience beats reciting it.

---

## Exercise 2: Fail fast with lock_timeout

**Goal:** Make the same ALTER give up instead of queueing.

**Steps:**

```sql
-- With session A still holding its transaction open:
SET lock_timeout = '2s';
ALTER TABLE orders ADD COLUMN discount_cents int;
```

**What you should see:** The statement errors after ~2 seconds instead of hanging, and normal queries keep flowing.

**Why it matters:** Q5's fix, proven: a failed migration you can retry beats a frozen table.

---

## Exercise 3: Expand–contract a column rename

**Goal:** Rename `name` to `full_name` the safe way (Q2, Q13).

**Steps:**

```sql
CREATE TABLE users (id serial PRIMARY KEY, name text);
INSERT INTO users (name) VALUES ('Asha'), ('Ravi'), ('Meera');
-- Expand
ALTER TABLE users ADD COLUMN full_name text;
-- Dual-write would happen in app code; simulate one new write:
INSERT INTO users (name, full_name) VALUES ('Kiran', 'Kiran');
-- Backfill
UPDATE users SET full_name = name WHERE full_name IS NULL;
-- Verify zero mismatches
SELECT count(*) FROM users WHERE full_name IS DISTINCT FROM name;
-- Contract (only after reads have switched)
ALTER TABLE users DROP COLUMN name;
```

**What you should see:** The mismatch query returns 0 before you drop anything.

**Why it matters:** The full Q13 walkthrough in miniature — add, dual-write, backfill, verify, drop.

---

## Exercise 4: Build an index concurrently

**Goal:** Add an index without blocking writes (Q6).

**Steps:**

```sql
-- Note: CONCURRENTLY cannot run inside a transaction block.
CREATE INDEX CONCURRENTLY idx_orders_total ON orders (total);
SELECT indexrelid::regclass, indisvalid FROM pg_index
WHERE indexrelid = 'idx_orders_total'::regclass;
```

**What you should see:** The index builds while inserts still succeed in another session, and `indisvalid` is true.

**Why it matters:** Q6's trade-off made real — slower build, no write block, validity check included.

---

## Exercise 5: Leave an invalid index behind, then clean it up

**Goal:** Experience the concurrent-build failure mode.

**Steps:**

```sql
CREATE UNIQUE INDEX CONCURRENTLY idx_users_full_name ON users (full_name);
-- Insert a duplicate first in a fresh table to force failure:
CREATE TABLE dupes (v int); INSERT INTO dupes VALUES (1), (1);
CREATE UNIQUE INDEX CONCURRENTLY idx_dupes_v ON dupes (v);  -- fails
SELECT indexrelid::regclass, indisvalid FROM pg_index WHERE NOT indisvalid;
DROP INDEX idx_dupes_v;  -- clean up before retrying
```

**What you should see:** The failed build leaves an INVALID index that you must drop before retrying.

**Why it matters:** Interviewers ask about this exact gotcha in Q6; now you've hit it yourself.

---

## Exercise 6: Batched backfill with checkpoints

**Goal:** Backfill 100k rows in small committed batches (Q7).

**Steps:**

```sql
ALTER TABLE orders ADD COLUMN total_cents bigint;
-- Repeat by id range; commit between batches.
UPDATE orders SET total_cents = total * 100
WHERE id BETWEEN 1 AND 5000 AND total_cents IS NULL;
SELECT count(*) FROM orders WHERE total_cents IS NULL;  -- progress check
```

**What you should see:** Each batch commits quickly, the remaining count drops steadily, and you can stop and resume any time.

**Why it matters:** Q7's pattern — small batches, checkpoints, resumable — is the answer; this is the muscle memory.

---

## Exercise 7: Feel the difference a table rewrite makes

**Goal:** Compare a metadata-only change with a rewriting one (Q9).

**Steps:**

```sql
\timing on
ALTER TABLE orders ADD COLUMN note text;              -- instant, metadata only
ALTER TABLE orders ALTER COLUMN total TYPE bigint;    -- rewrites the table
```

**What you should see:** The add is near-instant even at 100k rows; the type change takes visibly longer and locks throughout.

**Why it matters:** Q9 hinges on knowing which changes rewrite — timing both makes the distinction stick.

---

## Exercise 8: Test old code against new schema

**Goal:** Prove backward compatibility before rollout (Q3, Q11).

**Steps:**

```sql
-- Simulate "old code" queries after an expand migration:
ALTER TABLE users ADD COLUMN email text;
SELECT id, full_name FROM users LIMIT 3;   -- old query: still works
INSERT INTO users (full_name) VALUES ('Old Code User');  -- old write: works
```

**What you should see:** Old queries and writes succeed unchanged against the expanded schema.

**Why it matters:** This is the Q3 rule — both code versions alive on one schema — checked, not assumed.

---

## Exercise 9: Lint migrations for dangerous patterns

**Goal:** Build the CI guardrail from Q12.

**Steps:**

```bash
mkdir -p migrations
cat > migrations/001.sql <<'SQL'
ALTER TABLE users DROP COLUMN legacy_flag;
CREATE INDEX idx_users_email ON users (email);
SQL
grep -RniE "DROP COLUMN|RENAME" migrations/ && echo "needs explicit approval"
grep -Rni "CREATE INDEX" migrations/ | grep -v CONCURRENTLY && echo "non-concurrent index"
```

**What you should see:** Both dangerous patterns flagged before they ever reach a database.

**Why it matters:** Q12's guardrail in five lines — the cheapest outage prevention there is.
