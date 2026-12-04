# MLOps: Deploying & Operating Machine Learning Systems — Cheat Sheet

## Why ML deploys are different

Regular code has one artifact — the code. An ML system has three: the code, the data, and the trained model. The code can be perfect and the model can still be wrong, because the model's behaviour comes from the data it trained on, and that data keeps changing. And the failure mode differs: regular code fails loudly with an error, a model fails silently by giving confident wrong answers. Monitor the model's behaviour, not just its uptime.

## Training-serving skew

Skew is when the data a model sees in production doesn't match the data it trained on, so it performs worse live than offline. The classic cause is a feature computed two different ways — training fills missing values with the median, serving fills them with zero.

| Fix | How |
|---|---|
| One shared feature definition | Training and serving read the same feature code (feature store) |
| Distribution check | Log the features the model actually saw live; compare against training |

## Model versioning

Git versions code, but a model is code plus data plus hyperparameters plus the environment it trained in. A git hash alone captures one of those four.

| What the registry records | Why it matters |
|---|---|
| Code commit | Which code trained it |
| Dataset version | Which data trained it |
| Hyperparameters | Which settings trained it |
| Metrics + held-out set | How well it scored, and on what |
| Artifact location | Where the model file lives |

Without it, "which model is this, and what trained it?" has no answer during an incident.

## Experiment tracking

Every training run logs data version, code commit, hyperparameters, and metrics — in a tracker like MLflow. If a run isn't logged, it didn't happen: a result you can't reproduce is a story, not a result. The tracker also stops the team re-running the same experiment twice, and makes comparisons honest — same data split, same metric, same evaluation.

```bash
mlflow run . --experiment-name churn-model \
  -P data_version=s3://data/churn/v2026-11 \
  -P max_depth=6 -P learning_rate=0.05
```

## Testing an ML system — three layers

| Layer | What you test |
|---|---|
| Data | Schemas, missing-value rates, value ranges — a broken column fails the pipeline before training |
| Model | Beats a dumb baseline, passes on a held-out slice, behaves sanely on edge cases (empty input, single-feature change) |
| Pipeline | Train on a tiny dataset end to end and serve one prediction, so the whole path works before a full run |

Code passing doesn't mean the model is right.

## Feature store

A feature store defines each feature once and serves it to both training and serving — training reads historical values as of a point in time, serving reads the latest. It kills training-serving skew at the source and stops every team rebuilding the same feature ("days since last login" gets built once and reused by five models).

## Serving: packaging a model

Ship the model as a container with thin serving code — load the model, validate the input, run inference, return the prediction — and the exact dependencies baked in. The model file can be gigabytes, so pull it from the model registry at startup, pinned to a version, instead of baking it into the image layer: a new model becomes a config change, not a rebuild. The input schema is versioned, so a caller can't silently send a field the model never saw.

```dockerfile
FROM python:3.12-slim
COPY requirements.txt server.py ./
RUN pip install --no-cache-dir -r requirements.txt
CMD ["python", "server.py", "--model-version", "$MODEL_VERSION"]
```

## Batch vs real-time inference

| Mode | When | Why |
|---|---|---|
| Real-time API | A decision a user is waiting on (fraud check at checkout, recommendations on page load) | Answer needed in milliseconds |
| Batch | Scores needed later (daily churn scores, nightly risk reports) | Cheaper, simpler, and the whole output is inspectable before anyone sees it |

The deciding question is "is the user waiting?" — batch first unless they are.

## Rolling out a new model

| Stage | What happens | What you watch |
|---|---|---|
| Shadow | New model runs alongside the old one on live traffic; predictions logged, never returned | Would it have behaved? |
| Canary | 5% of traffic gets the new model | The business metric — approvals, clicks, false positives — not just latency |
| Full rollout | Everyone gets it | Same business metrics, old model one config change away as rollback |

A better offline metric is not a safe deploy — offline accuracy says nothing about live behaviour.

## Monitoring a model in production — three layers

| Layer | What you watch |
|---|---|
| Service | Latency, error rate, throughput — the same as any API |
| Data | Incoming feature distributions vs training, missing-value rates, prediction distribution |
| Outcome | The business metric the model exists for — approval rate, fraud caught, clicks |

The outcome is often delayed or partial (you don't know for weeks if a loan defaulted), so the data layer is the early warning.

## Data drift

Drift is when live data stops looking like training data. Detect it by comparing live feature distributions to training continuously — a PSI or KL divergence score per feature on a rolling window — with an alert when a feature crosses a threshold.

| Cause | Response |
|---|---|
| Broken upstream feed | Fix at the source |
| Genuine change in the world | Retrain the model |
| Seasonal shift | Check whether training data covered that season |

Set thresholds only on features that actually drive predictions, or the team learns to ignore the alerts.

## Retraining

Retrain on a trigger, not a calendar — a model retrained on schedule with unchanged data is the same model with extra cost.

```yaml
retrain_trigger:
  on: drift_alert OR new_data_threshold OR performance_drop
  steps:
    - train on latest data snapshot (same pipeline as v1)
    - evaluate vs production model on the same held-out set
    - promote ONLY if new model beats current AND passes shadow mode
```

Promote only if the new model beats the old one on the same held-out set — then it still goes through shadow and canary.

## The design, in one paragraph

Real-time serving from a feature store, every run logged in MLflow, models versioned in a registry, shadow then canary on business metrics, drift-triggered retraining, and rollback as a config change to the previous model version. The model is an artifact, not a code deploy — so it gets artifact versioning, staged rollouts, and behaviour monitoring, not just uptime checks.
