# DataOps & Operating Data Pipelines — Cheat Sheet

## DataOps vs DevOps

| | DevOps | DataOps |
|---|---|---|
| Ships | Code (a binary) | Data (a table) |
| "Did it work?" | Did the deploy succeed? | Did the data arrive — correct, fresh, complete? |
| Tests check | Code correctness | Data quality — nulls, duplicates, freshness, counts |
| Incidents | Site is down | Dashboard is wrong |

DataOps is DevOps for data — same CI/CD and testing discipline, but the artifact is a table that must be correct, fresh and complete every day.

## The four tools and their jobs

| Tool | Job | Don't make it do |
|---|---|---|
| Kafka | Moves data — streaming transport | Orchestration or transforms |
| Airflow | Orchestrates — what runs when, retries | Heavy compute or in-warehouse modelling |
| Spark | Processes — heavy transforms over big data | Scheduling or serving dashboards |
| dbt | Transforms inside the warehouse (SQL + tests) | Streaming or orchestration |

Kafka carries it, Airflow schedules it, Spark crunches it, dbt shapes it.

## Batch vs streaming

| | Batch | Streaming |
|---|---|---|
| Freshness | Hourly / daily | Seconds |
| Failure mode | Failed DAG — re-run it | Consumer lag, poison message, state rebuild |
| Cost | Bursts of compute | Always-on infrastructure |
| Default | Yes — pick this unless seconds matter | Only when someone must act in seconds |

Batch by default, streaming only when seconds matter.

## Reliable DAG rules

- Every task idempotent: overwrite the day's partition, never append blindly
- Retries with exponential backoff — not an instant hammer
- Alert on the task that failed, not the whole pipeline
- Backfills are a first-class operation: parametrise the run date, re-run one day
- Depend on the dataset and its freshness contract, not another team's cron

## Debugging a stuck DAG

| Check in order | What you're looking for |
|---|---|
| DAG parse errors | Bad import or top-level query stops the DAG loading silently |
| Scheduler / executor | Is the scheduler running? Are workers alive, pools full? |
| Task logs | What did the task actually do before it stopped? |
| What it's waiting on | A sensor for a file that never arrived — don't restart blindly |

## Data quality layers

| Layer | Check | Catches |
|---|---|---|
| Ingestion | Schema validation, quarantine bad rows | Malformed events |
| dbt tests | not-null, unique, accepted values, freshness | Broken models |
| Volume checks | Row count vs 7-day average, distribution shifts | Silent upstream failures |
| Rule | A failed test blocks the pipeline and pages someone | Wrong is worse than late |

## Schema evolution

| Change | Safe? | How |
|---|---|---|
| Add a column (with default) | Yes | Additive, no break |
| Rename / drop / retype | No — breaking | Expand → dual-write → migrate consumers → contract |
| Enforcement | Schema registry or dbt contract test | Fails the build, not the dashboard |

A schema is an API — additive is safe, renames go expand-dual-write-migrate-contract.

## Exactly-once, honestly

- True exactly-once delivery is a myth in distributed systems
- Real answer: idempotent writes + atomic checkpoint (results and offset commit together)
- A consumer that writes then commits separately will duplicate or lose records on every crash

## Late-arriving data

- Partition by event time, not arrival time — a late event lands in the right day
- Allow a lateness window (e.g. 3 days); later events go to a late-data path
- Recompute only the affected partitions — never the whole pipeline

## Where the money goes

| Cost driver | Fix |
|---|---|
| Full-table scans | Partition + cluster, filter on the partition key |
| Full rebuilds every run | Incremental dbt models — rebuild only the new partition |
| Dashboards nobody opens | Audit usage, delete the dead ones |
| Runaway queries | Query timeouts + cost tags per team |

Cut wasted compute, never the freshness the business relies on.

## Triage: dashboard number is wrong

Dashboard → table → model → source, in that order. Check the partition exists, the row count vs average, dbt test status, then upstream delivery and freshness. Classic causes: silent upstream failure, unannounced schema change, timezone shift, late data not yet backfilled. Postmortem: add the lineage and freshness check that would have caught it.

## Clickstream pipeline, one page

Kafka at the edge → raw events in object storage (immutable, hourly partitions) → Airflow daily DAG → dbt staging/clean/reporting (incremental, tested) → dashboard reads the reporting table only. Late events land in the right day because partitions are by event time.
