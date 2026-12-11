# Zero-Downtime Database Migrations & Schema Changes — Cheat Sheet

## Why migrations are the risky part

| | Code deploy | Migration |
|---|---|---|
| Undo | Roll back in a minute | Restore backup, lose writes |
| Blast radius | One service | Everything sharing the DB |
| Replacement | Fresh stateless copy | The data is the state |

## Expand–contract

| Step | Change | Who is affected |
|---|---|---|
| Expand | Add new column/table (additive only) | Old code ignores it |
| Migrate | Dual-write + batched backfill | Both shapes stay in sync |
| Switch | Reads move to new shape | Rollback still just code |
| Contract | Drop old column (later release) | One-way door — soak first |

## Rollout ordering

| Migration kind | When it runs |
|---|---|
| Expand (additive) | Before new code deploys |
| Contract (destructive) | After new code has soaked |
| Any migration | One explicit pipeline job — never on app boot |

## Lock behaviour

| Situation | What happens | Guardrail |
|---|---|---|
| DDL queues behind long transaction | New queries queue behind the DDL | `SET lock_timeout = '2s'` |
| Table-rewriting change | Lock held for the whole rewrite | Expand–contract instead |
| Metadata-only change | Near-instant | Safe, but verify per DB version |

## Online operations

| Operation | Safe way | Caveat |
|---|---|---|
| Add index (Postgres) | `CREATE INDEX CONCURRENTLY` | No transaction block; can leave INVALID index |
| Add index (MySQL) | Online DDL / gh-ost / pt-osc | Check algorithm + lock mode |
| Type change | New column + dual-write + backfill | In-place usually rewrites |
| Rename column | Never — expand–contract | Direct rename breaks running code |

## Backfill rules

| Rule | Why |
|---|---|
| Small batches by PK range | Short locks, small transactions |
| Commit between batches | Resumable, no giant rollback |
| Throttle / sleep | Let replicas catch up |
| Watch replication lag | Pause if it climbs |
| Checkpoint progress | Restart where you stopped |
| Verify with mismatch query | Zero mismatches before switching reads |

## Dual-write sequence

1. Expand: add new shape
2. Start dual-writing (old + new)
3. Backfill history in batches
4. Verify: mismatch count = 0
5. Switch reads to new shape
6. Stop old writes, then contract

## Rollback reality

| Situation | Move |
|---|---|
| New code misbehaves, schema expanded | Roll back code; schema sits harmless |
| Bad data written | Roll forward with a fix |
| Destructive step already ran | Restore snapshot — last resort |
| Before any contract step | Snapshot + soak period first |

## Testing checklist

- [ ] Timed against production-volume data, not empty staging
- [ ] Old code against new schema
- [ ] New code against old schema
- [ ] Kill migration halfway — recovery rehearsed
- [ ] Lock behaviour + estimated duration in the PR

## CI guardrails

| Guardrail | Catches |
|---|---|
| Versioned, checksummed migration files | Edited-after-run migrations |
| Lint: `DROP`, `RENAME` | Breaking changes sneaking in |
| Lint: non-concurrent `CREATE INDEX` | Write-blocking index builds |
| Review like code | Unstated lock/duration risk |
| Immutable once merged | History rewrites; fix forward instead |

## The rename walkthrough (one line)

Add → dual-write → backfill → verify zero mismatches → switch reads → soak → drop.
