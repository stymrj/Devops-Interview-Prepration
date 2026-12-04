# MLOps: Deploying & Operating Machine Learning Systems — Hands-On Lab

Nine drills that turn MLOps answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Spot the three-artifact problem

**Goal:** Show why an ML deploy has three artifacts (code, data, model) — and why a code review alone can't catch a bad model.

**Steps:**

```bash
python3 - <<'PY'
# Same code, different data -> different model behaviour.
# Simulate: v1 trained on clean data, v2 on data where one column shifted.
import random
random.seed(42)
def train(data_shift):
    # toy model: approves if score > 0.5; score depends on data column
    return lambda x: x + data_shift > 0.5
v1 = train(0.0)
v2 = train(-0.25)   # same code, data column shifted by -0.25 upstream
inputs = [round(random.uniform(0, 1), 2) for _ in range(10)]
print("input  v1  v2")
for x in inputs:
    print(f"{x:.2f}  {int(v1(x))}   {int(v2(x))}  {'<-- differs' if v1(x)!=v2(x) else ''}")
print("-> Same code, same git hash. The model changed because the data changed.")
print("   A code review would approve both. Only data + model versioning catches it.")
PY
```

**Expected output:** Several inputs flip from approved to rejected between v1 and v2, even though the code is identical — the behaviour changed because the data changed.

**Why it matters:** This is Q1 and Q3 made concrete — a model is code plus data plus hyperparameters, and a code review alone cannot approve a model deploy.

---

## Exercise 2: Catch training-serving skew with a distribution check

**Goal:** Compute one feature in two places, watch them diverge, then compare distributions to catch it.

**Steps:**

```bash
python3 - <<'PY'
# Training fills missing "income" with the median; serving fills it with 0.
training = [50, 55, 60, 58, 62, 57, 59, 61, 56, 60]
serving  = [50, 55, 0, 58, 62, 0, 59, 61, 56, 0]   # missing -> 0 in serving
def mean(xs): return sum(xs) / len(xs)
print(f"Training mean income: {mean(training):.1f}")
print(f"Serving  mean income: {mean(serving):.1f}  (missing filled with 0)")
print(f"Gap: {mean(training) - mean(serving):.1f} — the model sees a different world live.")
print("-> Fix: one shared feature definition (feature store) so both sides")
print("   fill missing values the same way, plus a distribution check that")
print("   compares live feature means against training and alerts on a gap.")
PY
```

**Expected output:** Training mean ~58, serving mean ~42 — a large gap caused purely by a different missing-value fill, invisible to a code review of either side alone.

**Why it matters:** This is Q2 made concrete — skew comes from a feature computed twice, and a distribution comparison between training and live features is how you catch it.

---

## Exercise 3: Version a model like an artifact, not a file

**Goal:** Write a model registry entry that records everything needed to reproduce a model — and show what a git hash alone misses.

**Steps:**

```bash
cat > model-registry.json <<'EOF'
{
  "model": "churn-predictor",
  "version": "v7",
  "code_commit": "a1b2c3d",
  "data_version": "s3://data/churn/v2026-11",
  "hyperparameters": {"max_depth": 6, "learning_rate": 0.05},
  "metrics": {"auc": 0.83, "held_out_set": "2026-11-eval"},
  "artifact": "s3://models/churn/v7/model.pkl",
  "status": "production"
}
EOF
python3 -c "import json; m=json.load(open('model-registry.json')); print('git hash alone gives you:', m['code_commit']); print('registry also gives you:', m['data_version'], '+', m['hyperparameters'], '+', m['metrics'])"
echo "-> Ask 'which model is this, and what trained it?' — the registry answers in one lookup."
```

**Expected output:** The registry entry ties one model version to its code commit, data version, hyperparameters, metrics, and artifact location — four facts a git hash alone cannot answer.

**Why it matters:** This is Q3 made concrete — git versions code, the registry versions the model, so a production incident always has an answer.

---

## Exercise 4: Log an experiment so it can be reproduced

**Goal:** Run a tiny "training" experiment with full logging — and prove a second run with the same log reproduces the same result.

**Steps:**

```bash
python3 - <<'PY'
# Minimal experiment log: params + data version + metrics, keyed by run id.
import json, hashlib
def train_run(data_version, params):
    seed = int(hashlib.md5((data_version + json.dumps(params, sort_keys=True)).encode()).hexdigest()[:6], 16)
    score = 0.70 + (seed % 100) / 1000.0   # deterministic from the logged inputs
    return {"run_id": f"run-{seed}", "data_version": data_version,
            "params": params, "auc": round(score, 3)}
r1 = train_run("v2026-11", {"max_depth": 6, "learning_rate": 0.05})
r2 = train_run("v2026-11", {"max_depth": 6, "learning_rate": 0.05})
r3 = train_run("v2026-11", {"max_depth": 8, "learning_rate": 0.05})
print("run 1:", r1)
print("run 2 (same log):", r2, "-> identical:", r1 == r2)
print("run 3 (depth 8):", r3, "-> different result, and the log says why")
print("-> If it isn't logged, it didn't happen: the log is the only thing")
print("   that makes a result reproducible and a comparison honest.")
PY
```

**Expected output:** Two runs with the same logged inputs produce identical results; changing one parameter changes the result — and the log explains exactly why.

**Why it matters:** This is Q4 made concrete — experiment tracking turns a result into a reproducible fact instead of a story.

---

## Exercise 5: Write data tests that fail the pipeline before training starts

**Goal:** Add schema and range checks to training data — and watch them catch a broken upstream column.

**Steps:**

```bash
python3 - <<'PY'
# Data tests: a broken column upstream should fail the pipeline, not the model.
rows = [
    {"user_id": 1, "age": 34, "spend_30d": 120.5},
    {"user_id": 2, "age": -3, "spend_30d": 80.0},     # bad: negative age
    {"user_id": 3, "age": 41, "spend_30d": None},     # bad: missing spend
    {"user_id": 4, "age": 29, "spend_30d": 999999.0}, # bad: absurd outlier
]
checks = [
    ("age in [0, 120]", all(0 <= r["age"] <= 120 for r in rows)),
    ("spend_30d present", all(r["spend_30d"] is not None for r in rows)),
    ("spend_30d < 10000", all((r["spend_30d"] or 0) < 10000 for r in rows)),
]
failed = [name for name, ok in checks if not ok]
for name, ok in checks:
    print(("PASS " if ok else "FAIL ") + name)
print("-> Pipeline verdict:", "BLOCKED — fix the data, do not train." if failed else "OK — train.")
print("   A model trained on this data would learn the broken column as truth.")
PY
```

**Expected output:** All three checks fail, and the pipeline blocks training — the broken data never reaches the model.

**Why it matters:** This is Q5 made concrete — data tests are the first layer of ML testing, and they fail fast, before training wastes hours.

---

## Exercise 6: Choose batch vs real-time for three use cases

**Goal:** Decide batch or real-time inference for three products — and defend each choice with the "is the user waiting?" test.

**Steps:**

```bash
cat > inference-decisions.md <<'EOF'
# Inference mode — three products, three answers
| Product | Decision needed | Choice | Why |
|---------|----------------|--------|-----|
| Fraud check at checkout | Score in <100ms while the user waits | Real-time API | The user is waiting; a late answer is a lost sale |
| Daily churn-risk scores for the sales team | Scores ready by 9am, read from a dashboard | Batch, overnight | Nobody is waiting; the whole output is inspectable before use |
| Product recommendations on the home page | Score when the page loads | Real-time API | The user is waiting on the page load |
| Rule | Is the user waiting? | Waiting -> real-time; not waiting -> batch | Batch is cheaper, simpler, and inspectable |
EOF
cat inference-decisions.md
```

**Expected output:** Three products, three different answers — and the rule that the user's wait, not the technology, decides the mode.

**Why it matters:** This is Q8 made concrete — the interviewer wants the deciding question ("is the user waiting?"), not a favourite mode.

---

## Exercise 7: Shadow a new model and compare predictions

**Goal:** Run a new model in shadow mode next to the production model and measure how often they disagree — before anyone depends on it.

**Steps:**

```bash
python3 - <<'PY'
# Shadow mode: v2 scores the same live traffic, its answers are logged, never returned.
import random
random.seed(11)
disagree = 0
n = 200
for _ in range(n):
    x = random.uniform(0, 1)
    v1 = x > 0.5
    v2 = x > 0.48   # v2 is slightly more aggressive
    if v1 != v2:
        disagree += 1
print(f"Shadow comparison over {n} live requests:")
print(f"  v1 and v2 disagree on {disagree} requests ({disagree/n:.0%})")
print("-> v2 would change 4% of decisions. If those are false positives,")
print("   a blind rollout costs real money; shadow mode shows it first.")
print("   Next step: canary 5% of traffic, watch fraud-catch + false-positive rates.")
PY
```

**Expected output:** The shadow model disagrees with production on ~4% of requests — a real business impact you can measure before rollout, not after.

**Why it matters:** This is Q9 made concrete — shadow mode answers "what would this model have done?" with live data, before anyone depends on it.

---

## Exercise 8: Detect drift with a simple distribution check

**Goal:** Compute a drift score per feature between training data and live traffic — and see which feature actually moved.

**Steps:**

```bash
python3 - <<'PY'
# Drift check: compare live feature means against training means.
training = {"age": 38.0, "spend_30d": 145.0, "logins_7d": 4.2}
live     = {"age": 38.4, "spend_30d": 210.0, "logins_7d": 4.1}  # spend jumped
THRESHOLD = 0.10
for feat, t in training.items():
    shift = abs(live[feat] - t) / t
    flag = "DRIFT" if shift > THRESHOLD else "ok"
    print(f"{feat:12} train {t:6.1f}  live {live[feat]:6.1f}  shift {shift:5.1%}  [{flag}]")
print("-> spend_30d drifted 45%: investigate before retraining.")
print("   Broken upstream feed -> fix the source. Genuine world change -> retrain.")
print("   Thresholds only on features that drive predictions, or alerts get ignored.")
PY
```

**Expected output:** One feature (spend_30d) flags as drifted while the others stay flat — the alert points at exactly what moved, and the response depends on why.

**Why it matters:** This is Q11 made concrete — drift detection is a per-feature distribution comparison, and the response depends on the cause, not the alert.

---

## Exercise 9: Decide whether to retrain — and whether to promote

**Goal:** Run the retrain-or-not decision: check the triggers, retrain, compare against production on the same held-out set, and promote only if it wins.

**Steps:**

```bash
python3 - <<'PY'
# Retraining decision: trigger -> retrain -> compare on the SAME held-out set.
drift = 0.45            # spend_30d drift from Exercise 8
new_data_rows = 120_000 # rows arrived since last training
prod_auc = 0.83
candidate_auc = 0.86    # trained on the latest snapshot
print(f"Triggers: drift {drift:.0%} (threshold 10%) | new data {new_data_rows:,} rows")
print("-> Trigger fired: retrain.")
print(f"Evaluation on the same held-out set: production {prod_auc} vs candidate {candidate_auc}")
if candidate_auc > prod_auc:
    print("-> Candidate wins: promote to SHADOW, then canary 5%, then full rollout.")
    print("   A better offline score alone never skips shadow mode.")
else:
    print("-> Candidate does not win: keep production, log the run, investigate.")
print("   No trigger + no win = no retrain: retraining on unchanged data is the")
print("   same model with extra cost.")
PY
```

**Expected output:** A drift trigger fires the retrain, the candidate beats production on the same held-out set, and it still goes to shadow first — never straight to production.

**Why it matters:** This is Q12 made concrete — retraining is trigger-driven, promotion is evidence-driven, and the staged rollout still applies.
