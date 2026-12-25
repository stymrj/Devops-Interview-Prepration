# Database Connection Pooling & PgBouncer in Production — Cheat Sheet

## The one-liner

Bound the database's connections with a pooler, multiplex many clients onto few server connections in transaction mode, and alert on client wait time before the database saturates.

## Why pool

- Postgres forks a backend process per connection; idle connections still cost RAM.
- App pools are per-process: 50 pods × pool 20 = 1,000 database connections.
- PgBouncer enforces one global limit and queues excess clients visibly.

## Pooling modes

| Mode | Server connection returned | Use when |
|---|---|---|
| Session | At client disconnect | Session state required (`LISTEN/NOTIFY`, advisory locks) |
| Transaction | After each transaction | Default for most apps |
| Statement | After each statement | Rare; breaks multi-statement transactions |

## Transaction mode breaks

- Session-level `SET` → use `SET LOCAL` inside the transaction.
- Prepared statements (test your PgBouncer version's support).
- Advisory locks and `LISTEN/NOTIFY` → separate session-mode pool.

## Sizing rules

- Start near 2–4× database CPU cores for active server connections.
- Tune from client wait time and active sessions, not pod count.
- A bigger pool moves the queue into Postgres; it does not add capacity.

## Key settings

```ini
pool_mode = transaction
default_pool_size = 20
max_client_conn = 1000
query_wait_timeout = 30
server_idle_timeout = 600
```

## Monitor these

- `SHOW POOLS;` — `cl_waiting`, `sv_active`, `sv_idle` per pool.
- `SHOW STATS;` — query counts, total wait time.
- `pg_stat_activity` — active vs idle vs idle-in-transaction, transaction age.
- Alert on: rising client wait, sustained waiting clients, old idle-in-transaction sessions.

## Incident first moves

1. Who holds connections? `select state, count(*) from pg_stat_activity group by state;`
2. Idle-in-transaction = app bug; cap clients at the pooler before raising limits.
3. Kill stuck sessions carefully (`pg_terminate_backend`) only with a reason.
4. Long term: fix pool sizes, statement timeouts, slow queries.

## Production checklist

- Sidecar per pod or HA central pooler — either way, sum pool sizes against the database limit.
- Stable endpoint (LB/DNS) so failover needs no app config change; app retries with backoff.
- PgBouncer credentials are production secrets; watch SCRAM vs MD5 auth setup.
