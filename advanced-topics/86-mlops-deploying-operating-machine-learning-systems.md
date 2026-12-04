# MLOps: Deploying & Operating Machine Learning Systems Interview Preparation Guide

*How to Answer MLOps Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Why ML Systems Are Different](#why-ml-systems-are-different)
2. [Training & Experiment Tracking](#training--experiment-tracking)
3. [Serving & Deployment](#serving--deployment)
4. [Monitoring, Drift & Retraining](#monitoring-drift--retraining)
5. [MLOps in Production](#mlops-in-production)

---

## Why ML Systems Are Different

### Q1: How is deploying an ML model different from deploying regular code?

**How to Answer:**

"I'd say regular code has one artifact — the code — and an ML system has three: the code, the data, and the trained model. The code can be perfect and the model can still be wrong, because the model's behaviour comes from the data it trained on, and that data keeps changing. That means a deploy isn't just shipping a new binary, it's shipping a new artefact whose behaviour you can't fully predict from a code review. And the failure mode is different too — regular code fails loudly with an error, a model fails silently by giving confident wrong answers. My line: code has one artifact, ML has three — code, data, and model — and a model fails silently with confident wrong answers, so you monitor its behaviour, not just its uptime."

**Key Point:** "Code has one artifact, ML has three — code, data, and model — and a model fails silently with confident wrong answers, so you monitor its behaviour, not just its uptime."

---

### Q2: What is training-serving skew, and how do you catch it?

**How to Answer:**

"I'd say training-serving skew is when the data your model sees in production doesn't match the data it trained on, so it performs worse live than it did offline. The classic cause is a feature computed two different ways — training used a batch job that fills missing values with the median, serving fills them with zero, and suddenly the model is seeing a different world. You catch it by making training and serving share the same feature code — one definition, two paths — and by logging the features the model actually saw in production and comparing their distributions to training. My line: skew means training and serving see different data, usually because a feature is computed twice — one shared feature definition and a distribution check between training and live features is how you catch it."

**Key Point:** "Skew means training and serving see different data, usually because a feature is computed twice — one shared feature definition and a distribution check between training and live features is how you catch it."

---

### Q3: Why does a model need versioning beyond git?

**How to Answer:**

"I'd say git versions your code, but a model is code plus data plus hyperparameters plus the environment it trained in — and git alone captures only one of those four. If you retrain on new data with the same code, the model changes completely, and a git hash tells you nothing about which data produced it. So you version the model as an artifact: a registry entry that records the code commit, the dataset version, the hyperparameters, and the metrics it scored. That way a production incident has an answer to 'which model is this, and what trained it' — without it, you're guessing. My line: git versions code, but a model is code plus data plus hyperparameters — the registry records all four, so 'which model is this' always has an answer."

**Key Point:** "Git versions code, but a model is code plus data plus hyperparameters — the registry records all four, so 'which model is this' always has an answer."

---

## Training & Experiment Tracking

### Q4: How do you track experiments so results are reproducible?

**How to Answer:**

"I'd say every training run gets a record — the dataset version, the code commit, the hyperparameters, and the metrics — in an experiment tracker like MLflow, and nothing counts unless it's in there. The rule is simple: if a run isn't logged, it didn't happen, because a result you can't reproduce is a story, not a result. The tracker also stops the team re-running the same experiment twice, and it makes the comparison honest — same data split, same metric, same evaluation, or the numbers mean nothing. My line: every run logs data version, code commit, hyperparameters, and metrics — if it isn't logged it didn't happen, because a result you can't reproduce is a story, not a result."

```bash
# Log everything a run depends on: data, code, params, metrics.
mlflow run . --experiment-name churn-model \
  -P data_version=s3://data/churn/v2026-11 \
  -P max_depth=6 -P learning_rate=0.05
# The tracker records the code commit + params + metrics for that run id,
# so any result can be reproduced from the log alone.
```

**Key Point:** "Every run logs data version, code commit, hyperparameters, and metrics — if it isn't logged it didn't happen, because a result you can't reproduce is a story, not a result."

---

### Q5: How do you test an ML system, beyond testing the code?

**How to Answer:**

"I'd say you test three layers, because the code passing doesn't mean the model is right. First, data tests: schemas, missing-value rates, and value ranges on the training data — a broken column upstream should fail the pipeline before training starts. Second, model tests: the model has to beat a dumb baseline, pass on a held-out slice, and behave sanely on edge cases like empty input or a single-feature change. Third, pipeline tests: train on a tiny dataset end to end and serve one prediction, so the whole path works before you spend hours on a full run. My line: test the data, test the model against a baseline and edge cases, and test the whole pipeline on a tiny dataset — code passing doesn't mean the model is right."

**Key Point:** "Test the data, test the model against a baseline and edge cases, and test the whole pipeline on a tiny dataset — code passing doesn't mean the model is right."

---

### Q6: What's a feature store, and what problem does it solve?

**How to Answer:**

"I'd say a feature store solves the training-serving skew problem by giving training and serving one shared definition of every feature. Without it, the training job computes 'average spend in the last 30 days' in a batch script, the serving code computes it in an API, and the two drift apart — that's the skew from Q2. With a feature store, the feature is defined once, and both sides read the same values from the same store — training reads historical values as of a point in time, serving reads the latest. It also stops every team rebuilding the same feature: 'days since last login' gets built once and reused by five models. My line: a feature store defines each feature once and serves it to both training and serving — one definition, no drift, and no team rebuilding the same feature five times."

**Key Point:** "A feature store defines each feature once and serves it to both training and serving — one definition, no drift, and no team rebuilding the same feature five times."

---

## Serving & Deployment

### Q7: How do you package a model for serving?

**How to Answer:**

"I'd say you ship the model as a container with the model file, the serving code, and the exact dependencies baked in — the same way you'd ship any service, plus the artifact. The model file is the tricky part: it can be gigabytes, so you don't bake it into the image layer if it changes often — you download it at startup from the model registry, pinned to a version. The serving code is deliberately thin: load the model, validate the input, run inference, return the prediction — all the feature logic lives in the feature store, not in the endpoint. And the contract matters: the endpoint's input schema is versioned, so a caller can't silently send a field the model never saw. My line: container with thin serving code, model artifact pulled from the registry at startup pinned to a version — and the input schema is versioned, so no caller can silently send a field the model never saw."

```dockerfile
# Thin serving image: code + deps baked in, model pulled at startup.
FROM python:3.12-slim
COPY requirements.txt server.py ./
RUN pip install --no-cache-dir -r requirements.txt
# MODEL_VERSION is pinned at deploy time; the file comes from the registry,
# not from the image layer, so a new model is a config change, not a rebuild.
CMD ["python", "server.py", "--model-version", "$MODEL_VERSION"]
```

**Key Point:** "Container with thin serving code, model artifact pulled from the registry at startup pinned to a version — and the input schema is versioned, so no caller can silently send a field the model never saw."

---

### Q8: Batch vs real-time inference — how do you choose?

**How to Answer:**

"I'd say the deciding question is when the answer is needed, and the honest answer is usually 'later than you think'. Real-time inference — an API that answers in milliseconds — is for decisions that happen while the user is waiting, like a fraud check at checkout or a recommendation on a page load. Batch inference — score a million rows overnight — is for everything else: daily churn scores, nightly risk reports, weekly personalisation. Batch is cheaper, simpler, and easier to test, because you can inspect the whole output before anyone sees it. The trap is building real-time first for a problem that only needs an answer once a day — you pay for latency, scaling, and on-call for nothing. My line: real-time is for decisions a user is waiting on, batch is for everything else — and batch is cheaper and inspectable, so start there unless the user is actually waiting."

**Key Point:** "Real-time is for decisions a user is waiting on, batch is for everything else — and batch is cheaper and inspectable, so start there unless the user is actually waiting."

---

### Q9: How do you roll out a new model version safely?

**How to Answer:**

"I'd say exactly like a code deploy — staged — but with a model-specific twist: you compare predictions, not just errors. First, shadow mode: the new model runs alongside the old one, sees the same live traffic, and its predictions are logged but never returned — so you can see if it would have behaved before anyone depends on it. Then a canary: five percent of traffic gets the new model, and you watch the business metric, not just latency — approvals, clicks, false positives. Then a full rollout, with the old model one config change away as a rollback. The trap is treating a better offline metric as a safe deploy — offline accuracy says nothing about live behaviour, and shadow mode is the only place that question gets answered. My line: shadow first, then canary, then full rollout — and watch the business metric, because a better offline score says nothing about live behaviour."

**Key Point:** "Shadow first, then canary, then full rollout — and watch the business metric, because a better offline score says nothing about live behaviour."

---

## Monitoring, Drift & Retraining

### Q10: What do you monitor on a model in production?

**How to Answer:**

"I'd say three layers, and most teams only watch the first. The first is the service: latency, error rate, throughput — the same as any API. The second is the data: the distribution of incoming features against training, missing-value rates, and prediction distribution — a model getting inputs it never trained on is a model about to be wrong. The third is the outcome: the business metric the model exists for — approval rate, fraud caught, clicks — because the model can be technically healthy and still useless if the world changed. And the honest part is that the outcome is often delayed or partial — you don't know for weeks if a loan defaulted — so you monitor the data layer as the early warning. My line: monitor the service, the data, and the outcome — and the data layer is the early warning, because the outcome is often weeks late."

**Key Point:** "Monitor the service, the data, and the outcome — and the data layer is the early warning, because the outcome is often weeks late."

---

### Q11: How do you detect and respond to data drift?

**How to Answer:**

"I'd say drift is when the live data stops looking like the training data, and you detect it by comparing the two distributions continuously, not by waiting for the business metric to fall. The simple version is a statistical check — a PSI or KL divergence score per feature, computed on a rolling window of live traffic against the training set — and an alert when a feature crosses a threshold. The response depends on the cause: a broken upstream feed gets fixed at the source, a genuine change in the world means the model needs retraining, and a seasonal shift means you check whether the training data covered that season at all. The trap is alerting on every wobble — set the threshold on the features that actually drive predictions, or the team learns to ignore the alerts. My line: compare live feature distributions to training continuously with a threshold per feature — a broken feed gets fixed at the source, a changed world means retrain, and the threshold only covers features that drive predictions."

**Key Point:** "Compare live feature distributions to training continuously with a threshold per feature — a broken feed gets fixed at the source, a changed world means retrain."

---

### Q12: When do you retrain a model, and how do you automate it?

**How to Answer:**

"I'd say you retrain on a trigger, not on a calendar, because a model retrained on schedule with unchanged data is just the same model with extra cost. The triggers are drift past a threshold, a performance drop on fresh labelled data, or a meaningful amount of new data arriving — and the retraining pipeline is the same pipeline that trained the first model, so the result is reproducible. The automation is a pipeline that watches for the trigger, retrains, evaluates against the current production model on the same held-out set, and only promotes the new model if it beats the old one. The trap is auto-promoting on a better offline score without shadow mode — the new model still goes through the staged rollout from Q9. My line: retrain on a trigger — drift, a performance drop, or real new data — and promote only if the new model beats the old one on the same held-out set, then still roll it out in stages."

```yaml
# Retraining trigger: drift alert -> retrain -> evaluate -> promote only if better.
# (Airflow-style sketch — the pipeline is the same one that trained v1.)
retrain_trigger:
  on: drift_alert OR new_data_threshold OR performance_drop
  steps:
    - train on latest data snapshot (same pipeline as v1)
    - evaluate vs production model on the same held-out set
    - promote ONLY if new model beats current AND passes shadow mode
```

**Key Point:** "Retrain on a trigger — drift, a performance drop, or real new data — and promote only if the new model beats the old one on the same held-out set, then still roll it out in stages."

---

## MLOps in Production

### Q13: Walk me through designing an ML system for fraud detection end to end.

**How to Answer:**

"I'd start from the decision and work backwards. A transaction comes in and the checkout needs a fraud score in under 100 milliseconds, so this is real-time inference — a containerised model behind an API, reading features from a feature store so training and serving share one definition. Training runs on a pipeline that logs every run to MLflow — data version, code commit, hyperparameters — and the model is versioned in a registry with its metrics. Deployment is shadow first, then a five-percent canary, watching the fraud-catch rate and the false-positive rate, not just latency. In production I monitor the service, the feature distributions for drift, and the outcome — and when drift crosses a threshold, the retraining pipeline kicks in, evaluates against the live model, and only promotes if it wins. And the rollback is a config change to the previous model version, because the model is an artifact, not a code deploy. My line: real-time serving from a feature store, every run logged, shadow then canary on business metrics, drift-triggered retraining, and rollback as a config change — that's the design, and everything else is detail."

**Key Point:** "Real-time serving from a feature store, every run logged, shadow then canary on business metrics, drift-triggered retraining, and rollback as a config change — that's the design, and everything else is detail."
