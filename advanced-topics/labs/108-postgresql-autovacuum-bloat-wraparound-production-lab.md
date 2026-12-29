# Lab 108 — PostgreSQL Autovacuum, Bloat & Wraparound: Hands-On Exercises

Use a throwaway PostgreSQL (Docker is perfect). Never run the destructive
exercises against a database you care about.

```bash
docker run -d --name pglab -e POSTGRES_PASSWORD=lab -p 5433:5432 postgres:16
psql "postgresql://postgres:lab@localhost:5433/postgres"
```

## Exercise 1 — Create dead tuples on purpose

```sql
CREATE TABLE orders (id serial PRIMARY KEY, status text, payload text);
INSERT INTO orders (status, payload)
SELECT 'new', repeat('x', 200) FROM generate_series(1, 100000);
UPDATE orders SET status = 'done' WHERE id % 2 = 0;
SELECT n_live_tup, n_dead_tup FROM pg_stat_user_tables WHERE relname = 'orders';
```

Note the dead-tuple count. Wait a minute — did autovacuum clean it up?

## Exercise 2 — Watch table size vs row count

```sql
SELECT pg_size_pretty(pg_total_relation_size('orders'));
UPDATE orders SET payload = repeat('y', 200);
SELECT pg_size_pretty(pg_total_relation_size('orders')), count(*) FROM orders;
```

The row count is flat but the file grew. That gap is bloat forming.

## Exercise 3 — Plain VACUUM and reusable space

```sql
VACUUM (VERBOSE, ANALYZE) orders;
SELECT pg_size_pretty(pg_total_relation_size('orders'));
```

Confirm the file barely shrank, then insert 50,000 more rows and check whether
the file grows or reuses the freed space.

## Exercise 4 — VACUUM FULL and its lock

In session A: `BEGIN; SELECT * FROM orders LIMIT 1;`
In session B: `VACUUM FULL orders;` — watch it wait for the lock.
Release session A with `ROLLBACK;` and observe the size afterwards.

## Exercise 5 — Block vacuum with an old snapshot

Session A: `BEGIN; SELECT count(*) FROM orders;` (leave it open)
Session B: update half the rows, run `VACUUM (VERBOSE) orders;` and read how
many dead tuples it says it cannot remove. Commit session A and vacuum again.

## Exercise 6 — Find the blocker like an on-call

```sql
SELECT pid, now() - xact_start AS age, state, wait_event_type, query
FROM pg_stat_activity WHERE xact_start IS NOT NULL ORDER BY age DESC;
```

Repeat with session A idle-in-transaction. Then set a guardrail:

```sql
ALTER DATABASE postgres SET idle_in_transaction_session_timeout = '5min';
```

## Exercise 7 — Tune autovacuum per table

```sql
ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.02,
                        autovacuum_vacuum_cost_limit = 2000);
SELECT reloptions FROM pg_class WHERE relname = 'orders';
```

Generate churn and time how quickly dead tuples return to near zero, before
and after the change.

## Exercise 8 — Visibility map and index-only scans

```sql
CREATE INDEX orders_status_idx ON orders (status);
EXPLAIN (ANALYZE) SELECT status FROM orders WHERE status = 'done';
VACUUM orders;
EXPLAIN (ANALYZE) SELECT status FROM orders WHERE status = 'done';
```

Compare "Heap Fetches" before and after vacuum sets the all-visible bits.

## Exercise 9 — Wraparound age, safely

```sql
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
SELECT relname, age(relfrozenxid) FROM pg_class
WHERE relkind = 'r' ORDER BY 2 DESC LIMIT 10;
SHOW autovacuum_freeze_max_age;
```

Write down at what age you'd page someone, and why that number and not another.

## Exercise 10 — Rebuild a bloated index concurrently

Bloat the index from Exercise 8 with several full-table updates, check its
size with `pg_size_pretty(pg_relation_size('orders_status_idx'))`, then:

```sql
CREATE INDEX CONCURRENTLY orders_status_idx2 ON orders (status);
DROP INDEX CONCURRENTLY orders_status_idx;
ALTER INDEX orders_status_idx2 RENAME TO orders_status_idx;
```

Compare sizes. Note that at no point was the table locked for writes.

## Clean-up

```bash
docker rm -f pglab
```
