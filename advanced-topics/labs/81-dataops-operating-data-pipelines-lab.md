# DataOps & Operating Data Pipelines — Hands-On Lab

Nine drills that turn DataOps answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Prove a pipeline task is idempotent

**Goal:** A load step that produces the same table whether it runs once or three times — a retry that can't duplicate data.

**Steps:**

```bash
mkdir -p dataops-lab && cd dataops-lab
python3 - <<'PY'
import json, os
# Simulated warehouse table: a dict keyed by (date, order_id).
table = {}
def load_daily(ds, rows):
    # Idempotent write: overwrite the day's partition, never append.
    for k in [k for k in table if k[0] == ds]:
        del table[k]
    for r in rows:
        table[(ds, r["order_id"])] = r
rows = [{"order_id": 1, "amount": 99}, {"order_id": 2, "amount": 49}]
load_daily("2026-11-29", rows)
load_daily("2026-11-29", rows)   # a retry — same input, same result
load_daily("2026-11-29", rows)   # and again
print("rows in table:", len(table), "-> no duplicates after 3 runs")
PY
cd ..
```

**Expected output:** `rows in table: 2` — three runs, two rows. An append-based load would show 6.

**Why it matters:** This is Q4 made concrete — idempotency is what makes retries safe, and retries are what make pipelines reliable.

---

## Exercise 2: Write a DAG with retries, backoff and a per-task alert

**Goal:** An Airflow-style DAG definition where each task has retries with exponential backoff and failures alert on the task, not the whole pipeline.

**Steps:**

```bash
cat > dag_example.py <<'EOF'
from datetime import timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.utils.dates import days_ago

default_args = {
    "owner": "data-platform",
    "retries": 3,
    "retry_delay": timedelta(minutes=5),          # backoff, not an instant hammer
    "retry_exponential_backoff": True,
    "max_retry_delay": timedelta(minutes=30),
    "on_failure_callback": lambda ctx: print(     # alert names the task
        f"ALERT: task {ctx['task_instance'].task_id} failed in DAG {ctx['dag'].dag_id}"),
}
with DAG("daily_orders", default_args=default_args,
         start_date=days_ago(1), schedule_interval="@daily",
         catchup=False) as dag:
    extract = PythonOperator(task_id="extract", python_callable=lambda: print("extract ok"))
    transform = PythonOperator(task_id="transform", python_callable=lambda: print("transform ok"))
    load = PythonOperator(task_id="load", python_callable=lambda: print("load ok"))
    extract >> transform >> load
EOF
python3 -c "import ast; ast.parse(open('dag_example.py').read()); print('DAG parses clean — retries, backoff and per-task alert are set')"
```

**Expected output:** `DAG parses clean` — and note the failure callback names the task, so the 3am page says which step broke.

**Why it matters:** This is Q4 — the DAG's reliability lives in these four lines, not in the business logic.

---

## Exercise 3: Catch bad data with a dbt-style test before it publishes

**Goal:** A small test suite that blocks a bad table — null keys, duplicate IDs, an out-of-range value — the way dbt tests block a model.

**Steps:**

```bash
python3 - <<'PY'
# Simulated modelled table: orders that should be clean.
orders = [
    {"order_id": 1, "user_id": 10, "amount": 99.0},
    {"order_id": 2, "user_id": 11, "amount": 49.0},
    {"order_id": 2, "user_id": 12, "amount": -5.0},   # duplicate id AND negative amount
    {"order_id": 3, "user_id": None, "amount": 20.0}, # null user
]
failures = []
ids = [o["order_id"] for o in orders]
if len(ids) != len(set(ids)):
    failures.append("unique test failed: duplicate order_id")
if any(o["user_id"] is None for o in orders):
    failures.append("not_null test failed: user_id is null")
if any(o["amount"] < 0 for o in orders):
    failures.append("accepted range failed: negative amount")
print("TESTS FAILED — pipeline blocked:" if failures else "all tests passed — publish")
for f in failures:
    print(" -", f)
PY
```

**Expected output:** Three failures listed, pipeline blocked — the dashboard never sees this table.

**Why it matters:** This is Q7 — a wrong dashboard is worse than a late one, so the test blocks the publish.

---

## Exercise 4: Spot the silent break with a row-count check

**Goal:** A freshness/count monitor that catches an upstream failure even when every row looks valid.

**Steps:**

```bash
python3 - <<'PY'
# Daily order counts for the last 7 days; today looks "fine" row by row, but the count collapsed.
counts = {"2026-11-23": 12400, "2026-11-24": 13100, "2026-11-25": 12800,
          "2026-11-26": 12600, "2026-11-27": 12900, "2026-11-28": 12700,
          "2026-11-29": 7400}
history = list(counts.values())[:-1]
avg = sum(history) / len(history)
today = counts["2026-11-29"]
drop = (avg - today) / avg * 100
print(f"7-day avg: {avg:.0f}, today: {today} ({drop:.0f}% drop)")
print("ALERT: row count dropped >20% — upstream likely broke, even though rows look valid"
      if drop > 20 else "count within normal range")
PY
```

**Expected output:** A 42% drop flagged — the schema tests all passed, but the volume check caught the break.

**Why it matters:** This is Q7 — row-count and distribution checks catch the failures that per-row validation never sees.

---

## Exercise 5: Handle late-arriving data by event time

**Goal:** Show why partitioning by event time (not arrival time) keeps a late event in the right day's data.

**Steps:**

```bash
python3 - <<'PY'
# Two events for 2026-11-27 that arrive on 2026-11-29 — a late mobile event.
events = [
    {"event_id": "e1", "event_date": "2026-11-27", "arrived": "2026-11-27"},
    {"event_id": "e2", "event_date": "2026-11-27", "arrived": "2026-11-29"},  # late
]
by_event_time, by_arrival_time = {}, {}
for e in events:
    by_event_time.setdefault(e["event_date"], []).append(e["event_id"])
    by_arrival_time.setdefault(e["arrived"], []).append(e["event_id"])
print("partitioned by EVENT time :", by_event_time)
print("partitioned by ARRIVAL time:", by_arrival_time)
print("-> event-time keeps e2 in Nov 27 where it belongs; arrival-time pollutes Nov 29")
PY
```

**Expected output:** Event-time puts both events in Nov 27; arrival-time splits them — and the Nov 29 report would be wrong.

**Why it matters:** This is Q10 — partition by event time, or every late event corrupts the day it happens to arrive.

---

## Exercise 6: Prove effectively-once with an atomic checkpoint

**Goal:** A consumer that writes its result and its offset together, so a crash can't duplicate or lose a record.

**Steps:**

```bash
python3 - <<'PY'
# Simulated sink: results and checkpoint committed atomically (one dict write).
sink, checkpoint = {}, None
def process_batch(messages, offset):
    global checkpoint
    staged = dict(sink)          # stage the writes
    for m in messages:
        staged[m["id"]] = m["value"]
    # Atomic commit: results + offset land together, or neither does.
    sink.update(staged)
    checkpoint = offset
    return checkpoint
msgs = [{"id": "k1", "value": 10}, {"id": "k2", "value": 20}]
process_batch(msgs, offset=2)
process_batch(msgs, offset=2)    # crash-retry replays the same batch
print("sink:", sink, "| checkpoint:", checkpoint)
print("-> replay wrote the same keys again, no duplicates: effectively-once")
PY
```

**Expected output:** The sink holds each key once despite the replay — idempotent writes plus an atomic checkpoint.

**Why it matters:** This is Q9 — exactly-once delivery is a myth, but idempotent writes with atomic checkpoints are the real answer.

---

## Exercise 7: Find the expensive query and fix it

**Goal:** Rewrite a full-scan query into a partitioned, incremental one — the most common data-cost win.

**Steps:**

```bash
cat > query-cost.md <<'EOF'
# Before: scans the whole table every run (the bill driver)
SELECT user_id, SUM(amount) FROM orders GROUP BY user_id;

# After: yesterday's partition only, incremental model
SELECT user_id, SUM(amount) FROM orders
WHERE event_date = CURRENT_DATE - INTERVAL '1' DAY
GROUP BY user_id;

# The three fixes, in order:
# 1. Partition the table by event_date and filter on it (prunes 364/365 of the data).
# 2. Make the dbt model incremental — rebuild only the new partition.
# 3. Put a query timeout + cost tag on the job so a runaway query can't burn the budget.
EOF
cat query-cost.md
```

**Expected output:** The same answer, a fraction of the scan — and the timeout means one bad query can't eat the month's budget.

**Why it matters:** This is Q11 — in a warehouse, compute is the bill, and partition pruning plus incremental models is where the money is saved.

---

## Exercise 8: Triage a wrong dashboard number backwards

**Goal:** A written triage checklist that works from the dashboard back to the source, with the check at each layer.

**Steps:**

```bash
cat > triage-checklist.md <<'EOF'
# Triage: "revenue is 40% low today"
1. Dashboard layer: is the dashboard reading the right table/partition? Is the latest
   partition actually present, or is it showing yesterday's data?
2. Table layer: row count vs 7-day average (see Exercise 4). Nulls in the key columns?
3. Model layer: did dbt tests pass on the last run? When did the model last succeed?
4. Source layer: did the upstream pipeline deliver? Did its freshness check pass?
   Did a producer deploy a schema change?
5. Classic causes, in order: silent upstream failure, unannounced schema change,
   timezone shift moving a day's rows, late data not yet backfilled.
6. Postmortem action: add the lineage view and the freshness check that would
   have caught this — triage should take minutes next time, not hours.
EOF
cat triage-checklist.md
```

**Expected output:** A checklist that starts at the dashboard and ends at the source — never the other way round.

**Why it matters:** This is Q12 made concrete — backwards triage finds the layer that broke instead of debugging the whole chain.

---

## Exercise 9: Sketch the full clickstream pipeline on one page

**Goal:** A one-page architecture for events → warehouse → daily report, with the tool at each step and the test that guards it.

**Steps:**

```bash
cat > clickstream-pipeline.md <<'EOF'
# Clickstream pipeline: events -> daily report
| Stage | Tool | Guard |
|-------|------|-------|
| Edge ingest | App -> Kafka topic `clicks` (keyed by user_id) | Schema registry rejects bad events |
| Raw landing | Streaming job -> object storage, hourly partitions | Immutable raw — never rewritten |
| Orchestration | Airflow DAG `daily_clicks`, @daily | Idempotent tasks, backoff retries, per-task alerts |
| Modelling | dbt: staging -> clean -> reporting tables, incremental | Tests on every model (unique, not-null, freshness) |
| Reporting | Dashboard reads reporting table only | Row-count check vs 7-day average before publish |
| Late data | Partition by event time; lateness window 3 days | Late path recomputes affected partitions only |
| Observability | Lineage + freshness SLA per table | Alert if a table misses its SLA by 30 min |
| Cost | Partition pruning, incremental models, query timeouts | Weekly cost review, jobs tagged by team |
EOF
cat clickstream-pipeline.md
```

**Expected output:** A pipeline where every stage names its tool and its guard — and the late event lands in the right day.

**Why it matters:** This is Q13 made concrete — a pipeline design is a chain of tools, each with a test that guards it.
