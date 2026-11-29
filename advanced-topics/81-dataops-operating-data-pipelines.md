# DataOps & Operating Data Pipelines at Scale Interview Preparation Guide

*How to Answer DataOps Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [DataOps Fundamentals](#dataops-fundamentals)
2. [Orchestration & Scheduling](#orchestration--scheduling)
3. [Data Quality & Schema](#data-quality--schema)
4. [Scale, Cost & Incidents](#scale-cost--incidents)
5. [DataOps in Production](#dataops-in-production)

---

## DataOps Fundamentals

### Q1: What is DataOps, and how is it different from DevOps?

**How to Answer:**

"I'd say DataOps is DevOps applied to data pipelines — same ideas, different product. DevOps ships code reliably; DataOps ships data reliably, which means the 'artifact' isn't a binary, it's a table that has to be correct, fresh and complete every single day. The core practices carry over — version control, CI/CD, automated testing, monitoring — but the tests check data quality, not just code correctness, and the incidents are 'the revenue dashboard is wrong' rather than 'the site is down.' My line: DevOps asks 'did the deploy work?', DataOps asks 'did the data arrive, and can I trust it?'"

**Key Point:** "DataOps is DevOps for data — same CI/CD and testing discipline, but the artifact is a table that must be correct, fresh and complete every day."

---

### Q2: Airflow, dbt, Spark, Kafka — which tool does what in a pipeline, and how do you pick?

**How to Answer:**

"I'd map them by job, not by hype. Kafka moves data — it's the streaming transport, the log that producers write to and consumers read from. Airflow orchestrates — it decides what runs when, in what order, and retries when a step fails. Spark processes — it's the compute engine for heavy transforms over big datasets. dbt transforms inside the warehouse — it turns raw tables into clean, modelled ones with SQL and tests. My line: Kafka carries it, Airflow schedules it, Spark crunches it, dbt shapes it — and if you try to make one tool do another's job, the pipeline gets painful fast."

**Key Point:** "Kafka carries data, Airflow schedules it, Spark crunches it, dbt shapes it in the warehouse — pick by job, not by hype."

---

### Q3: Batch vs streaming — when do you pick each, and what changes operationally?

**How to Answer:**

"I'd start with the freshness the business actually needs. Batch is fine when hourly or daily is enough — it's simpler to reason about, easier to re-run, and cheaper, because you pay for compute in bursts. Streaming earns its complexity only when someone has to act in seconds — fraud detection, live inventory, real-time alerts. Operationally the shift is big: batch fails are a failed DAG you re-run; streaming fails are a consumer that fell behind, a poison message, or state that needs rebuilding. My line: batch by default, streaming only when seconds matter — and never stream just because it sounds modern."

**Key Point:** "Batch by default — simpler, cheaper, re-runnable; stream only when someone must act in seconds."

---

## Orchestration & Scheduling

### Q4: How do you design a DAG that actually runs reliably — retries, idempotency, backfills?

**How to Answer:**

"I'd design around one rule: every task must be safe to run twice. That means idempotent writes — merge or overwrite a partition, never append blindly — so a retry doesn't duplicate a day's data. Retries get a backoff, not an instant hammering, and the DAG has a clear failure mode: alert on the task, not on the whole pipeline, so I know exactly which step broke. Backfills are a first-class operation, not a hack — I parametrise the run date and can re-run any single day without touching the others. My line: idempotent tasks, backoff retries, per-task alerts, and backfills that work by design — that's what reliable means in practice."

```python
# Idempotent by design: overwrite the day's partition, never append blindly.
# A retry then produces the same table, not a doubled one.
def load_daily_orders(ds):
    df = spark.read.parquet(f"s3://raw/orders/date={ds}/")
    (df.write.mode("overwrite")
       .partitionBy("date")
       .parquet("s3://curated/orders/"))
```

**Key Point:** "Idempotent tasks, backoff retries, per-task alerts, and backfills that work by design — a retry must never duplicate data."

---

### Q5: What breaks most often in Airflow, and how do you debug a stuck DAG?

**How to Answer:**

"I'd check the usual suspects in order. First, the scheduler — is it actually running, and is the DAG file parsing without errors? A bad import or a top-level query in the DAG file silently stops the whole DAG from loading. Second, the executor — are workers alive, or is the queue full because one task is hogging a pool slot? Third, the task itself — logs, then the upstream dependency that never produced its data. The trap people fall into is restarting the scheduler when the real problem is a task waiting on a sensor for a file that never arrived. My line: parse errors first, then workers and pools, then the task logs — and check what the task is waiting on before restarting anything."

**Key Point:** "Debug in order — DAG parse errors, then scheduler and pools, then task logs and what the task is waiting on."

---

### Q6: How do you handle dependencies between pipelines without turning them into spaghetti?

**How to Answer:**

"I'd say the trick is explicit contracts, not hidden coupling. One pipeline declares what it produces — a table, a partition, a freshness promise — and the next declares what it consumes. In Airflow that means sensors or dataset triggers on the upstream's output, not cron schedules that just hope the upstream finished in time. The thing I avoid is a DAG that reaches into another team's tables directly — the moment they rename a column, my pipeline breaks at 3am. My line: depend on the dataset and its freshness contract, not on the other team's schedule or their internal tables."

**Key Point:** "Depend on the dataset and its freshness contract — never on another team's cron schedule or internal tables."

---

## Data Quality & Schema

### Q7: How do you catch bad data before it reaches a dashboard?

**How to Answer:**

"I'd layer the checks where the data actually flows. At ingestion: schema validation — reject or quarantine rows that don't match, don't silently coerce them. In dbt: tests on the modelled tables — not-null on keys, unique on IDs, accepted values on enums, and freshness checks on the source. And the one people forget: row-count and distribution checks — if today's orders are 40% lower than yesterday's average, something upstream broke even though every row looks valid. The rule I follow: a failed test blocks the pipeline and pages someone, because a wrong dashboard is worse than a late one. My line: validate at ingestion, test in dbt, watch the counts — and never let a bad table publish quietly."

**Key Point:** "Validate at ingestion, test in dbt, watch row counts — and a failed test blocks the pipeline, because wrong is worse than late."

---

### Q8: Schema changes — how do you evolve a schema without breaking downstream?

**How to Answer:**

"I'd treat a schema change like an API change, because that's exactly what it is. Additive changes are safe — a new column with a default is fine. Renames and type changes are breaking, so I do expand-and-contract: add the new column, dual-write both for a while, migrate consumers, then drop the old one. The contract is enforced, not assumed — a schema registry or a dbt contract test fails the build if a producer drops a field a consumer needs. My line: additive is safe, renames are breaking — expand, dual-write, migrate, then contract, and let the contract test catch the rest."

```sql
-- dbt contract: the model promises these columns and types.
-- A producer dropping `order_id` now fails the build, not the dashboard.
-- models/orders.sql
{{ config(materialized='table', contract={'enforced': true}) }}
select
  order_id::varchar as order_id,
  user_id::varchar as user_id,
  amount::numeric(12, 2) as amount
from {{ ref('stg_orders') }}
```

**Key Point:** "A schema is an API — additive changes are safe, renames go expand-dual-write-migrate-contract, and contract tests enforce it."

---

### Q9: Exactly-once processing — what does it actually mean in a data pipeline?

**How to Answer:**

"I'd be honest about this one: true exactly-once delivery is a myth in distributed systems — what you can actually get is effectively-once processing. The trick is idempotent writes plus transactional offsets: the consumer writes its results and its checkpoint in one atomic step, so a crash either commits both or neither, and a retry can't double-count. Kafka plus a transactional sink gets you there; a naive consumer that writes then commits its offset separately will duplicate or lose records on every crash. My line: don't promise exactly-once delivery — promise idempotent writes with atomic checkpoints, and that's effectively once."

**Key Point:** "Exactly-once delivery is a myth — idempotent writes plus atomic checkpoints give you effectively-once, and that's the real answer."

---

## Scale, Cost & Incidents

### Q10: Late-arriving data — how do you handle it without re-running everything?

**How to Answer:**

"I'd say you plan for it, because it always happens — a mobile event arrives three days late, a partner file lands on Monday for Friday. The fix is watermarks and late-data handling: the pipeline accepts events up to a defined lateness window, and anything later goes to a late-data path that recomputes just the affected partitions. The design rule is partition by event time, not arrival time, so a late event lands in the right day's data instead of polluting today's. And I keep a cheap backfill path for the same reason — re-running one partition beats re-running a month. My line: partition by event time, allow a lateness window, and re-run the affected partitions — never the whole pipeline."

**Key Point:** "Partition by event time, allow a lateness window, and re-run only the affected partitions — never the whole pipeline."

---

### Q11: Where does the money go in data pipelines, and how do you cut the bill without losing trust?

**How to Answer:**

"I'd start by finding the spend, not guessing. In a warehouse it's almost always compute — badly written queries scanning whole tables, or dbt models rebuilt from scratch every run when only yesterday changed. The fixes are boring and they work: partition and cluster the big tables, make incremental models actually incremental, kill the dashboards nobody opens, and set query timeouts so one runaway query can't burn the budget. The trap is cutting the wrong thing — dropping freshness from hourly to daily to save money, and then the business stops trusting the data. My line: cut the wasted compute, never the freshness the business actually uses — and tag every job by team so the bill has an owner."

**Key Point:** "Cut wasted compute — partitions, incremental models, dead dashboards — never the freshness the business relies on."

---

### Q12: A dashboard number is wrong — how do you triage it?

**How to Answer:**

"I'd work backwards from the wrong number, not forwards from the code. First, check the table the dashboard reads — is the row count sane, is the latest partition actually there? Then check the model that built it — did dbt tests pass, and when did they last run? Then the source — did the upstream pipeline deliver, and did its freshness check pass? The classic causes are a silent upstream failure, a schema change nobody told the model about, or a timezone bug that quietly shifted a day's worth of rows. The fix I always push for afterwards is lineage — if I can see the dashboard's full upstream chain in one place, the next triage takes minutes, not hours. My line: dashboard → table → model → source, and the postmortem is always 'add the lineage and the freshness check that would have caught this.'"

**Key Point:** "Triage backwards — dashboard, table, model, source — and the postmortem is always the lineage and freshness check that would have caught it."

---

### Q13: Walk me through building a clickstream pipeline — events to a daily report, end to end.

**How to Answer:**

"I'd start at the edge: the app sends events to Kafka, each with a user ID, an event type and an event timestamp — and I partition by event time from the start, because late mobile events are guaranteed. A streaming job lands the raw events into cheap object storage, partitioned by hour, as the immutable source of truth — nothing downstream ever rewrites raw. Airflow runs the daily batch: dbt models clean the raw events, dedupe by event ID, join in the user dimension, and build the reporting tables incrementally, with tests on every model and a freshness check on the source. The report itself reads the modelled table, and the whole chain has lineage, so when the number looks wrong I can trace it back to the raw event. My line: Kafka at the edge, raw in storage as the truth, dbt for the models, tests at every step — and the late event lands in the right day because I partitioned by event time."

**Key Point:** "Kafka at the edge, raw events as the immutable truth, dbt for models, tests at every step — partition by event time so late data lands in the right day."
