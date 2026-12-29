# Cheat Sheet 108 — PostgreSQL Autovacuum, Bloat & Wraparound

## One-liners

- MVCC updates write a new row version; the old one becomes a **dead tuple**.
- **VACUUM** removes dead tuples, space reusable *inside* the table, file rarely shrinks.
- **VACUUM FULL** rewrites the table, reclaims disk, exclusive lock — maintenance window only.
- **ANALYZE** refreshes planner statistics; removes nothing.
- **Freezing** marks old tuples visible-to-all; prevents transaction ID wraparound.

## Autovacuum trigger (defaults)

```
dead tuples > autovacuum_vacuum_threshold (50)
            + autovacuum_vacuum_scale_factor (0.2) × live rows
```

20% is far too lazy for big tables → lower the scale factor per table.

## Queries you'll actually run

```sql
-- Worst dead-tuple tables + sizes
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum,
       pg_size_pretty(pg_total_relation_size(relid))
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;

-- Who is pinning the vacuum horizon?
SELECT pid, now() - xact_start AS age, state, query
FROM pg_stat_activity WHERE xact_start IS NOT NULL ORDER BY age DESC;

-- Wraparound age
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
SELECT relname, age(relfrozenxid) FROM pg_class
WHERE relkind = 'r' ORDER BY 2 DESC LIMIT 10;
```

## Tuning knobs

| Knob | Default | When to touch |
|---|---|---|
| `autovacuum_vacuum_scale_factor` | 0.2 | Lower (0.01–0.05) on big hot tables |
| `autovacuum_vacuum_cost_limit` | 200 | Raise if vacuum can't keep up |
| `autovacuum_vacuum_cost_delay` | 2ms | Lower with care — IO impact |
| `autovacuum_max_workers` | 3 | Raise if many tables churn at once |
| `autovacuum_freeze_max_age` | 200M | Anti-wraparound trigger |
| `idle_in_transaction_session_timeout` | 0 (off) | Set it — idle sessions pin vacuum |

Per table: `ALTER TABLE t SET (autovacuum_vacuum_scale_factor = 0.02);`

## Bloat fixes without downtime

- Table: **pg_repack** (online rebuild, brief final lock).
- Index: `CREATE INDEX CONCURRENTLY` → drop old concurrently.
- Always fix the cause first (churn vs vacuum lag, old snapshot).

## Dashboard / alert on

1. Dead tuples per table (trend)
2. Time since last autovacuum per table
3. Oldest transaction / snapshot age
4. `age(datfrozenxid)` — wraparound headroom
5. Table size growth vs row count (bloat early warning)

## Interview traps

- "VACUUM will shrink my table" → No, plain VACUUM reuses space internally.
- "Turn autovacuum off for performance" → Bloat + wraparound risk; tune instead.
- "Vacuum is running, so we're fine" → Check it's *finishing*; old snapshots pin it.
- Slow index-only scans → visibility map bits need VACUUM to be set.
