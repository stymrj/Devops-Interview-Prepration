# CI/CD at Scale: Pipeline Engineering for Large Teams — Hands-On Lab

Nine drills that turn CI/CD-at-scale answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Find the bottleneck in a slow pipeline

**Goal:** Given a pipeline timing breakdown, find the one fix that buys the most time — and say why the other fixes don't.

**Steps:**

```bash
python3 - <<'PY'
# Pipeline timing for one push (minutes). Find where the time actually goes.
stages = {"checkout": 1, "install deps": 6, "lint": 2, "unit tests": 18,
          "security scan": 4, "docker build": 9, "deploy": 3}
total = sum(stages.values())
for stage, mins in sorted(stages.items(), key=lambda kv: -kv[1]):
    print(f"{stage:15} {mins:2} min  ({mins/total:.0%} of pipeline)")
print(f"{'TOTAL':15} {total:2} min")
print("-> unit tests (18 min) + install deps (6 min) = 24 of 43 min.")
print("   Fix: shard tests across 4 runners (~5 min) + cache deps (~1 min).")
print("   A faster runner would shave seconds; rebuilding the design saves ~19 min.")
PY
```

**Expected output:** Unit tests and dependency install dominate the pipeline; sharding plus caching saves ~19 minutes, while a faster runner barely moves the total.

**Why it matters:** This is Q5 and Q8 made concrete — you fix the design (build only what changed, cache, parallelise) before you buy faster hardware.

---

## Exercise 2: Monorepo or polyrepo — decide for three orgs

**Goal:** Pick monorepo or polyrepo for three different organisations — and defend each choice.

**Steps:**

```bash
cat > repo-decisions.md <<'EOF'
# Repo strategy — three orgs, three answers
| Org | Need | Choice | Why |
|-----|------|--------|-----|
| Fintech, 12 services, teams ship together | Atomic cross-service changes, one shared library | Monorepo + affected-only builds | Changes land together; build only what a PR touches |
| Marketplace, 200 services, teams ship independently | Own deploy cadence, own pipeline, no coupling | Polyrepo + one shared template | Independent shipping; the template keeps pipelines identical |
| Startup, 3 services, 6 engineers | Speed over structure | Polyrepo, simple workflows | No monorepo tooling to maintain yet; revisit at ~20 services |
| Rule | Coupling decides | Shared services change together -> monorepo; independent teams -> polyrepo |
EOF
cat repo-decisions.md
```

**Expected output:** Three orgs, three different answers — and the rule that coupling, not fashion, decides the repo strategy.

**Why it matters:** This is Q2 made concrete — the interviewer wants the trade-off and the deciding question, not a favourite.

---

## Exercise 3: Write one reusable pipeline template

**Goal:** Replace three copy-pasted workflows with a single reusable workflow that every service calls.

**Steps:**

```bash
mkdir -p .github/workflows
cat > .github/workflows/service-ci.yml <<'EOF'
# Shared template (lives in the platform repo): build, test, scan, publish.
name: service-ci
on:
  workflow_call:
    inputs:
      language: {required: true, type: string}
      test-command: {required: true, type: string}
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Test
        run: ${{ inputs.test-command }}
      - name: Scan image
        run: echo "trivy scan runs here — same gate for every service"
EOF
cat > .github/workflows/ci.yml <<'EOF'
# What a service repo contains: four lines, no copy-paste.
jobs:
  ci:
    uses: acme/platform-pipelines/.github/workflows/service-ci.yml@v3
    with:
      language: go
      test-command: go test ./...
    secrets: inherit
EOF
echo "Template: $(grep -c '' .github/workflows/service-ci.yml) lines (owned once)"
echo "Service workflow: $(grep -c '' .github/workflows/ci.yml) lines (config only)"
```

**Expected output:** The shared template holds the whole pipeline; each service repo holds a few lines of config — and a fix to the template reaches every service in one change.

**Why it matters:** This is Q4 made concrete — one template owned by the platform, thin config per service, never two hundred hand-written pipelines.

---

## Exercise 4: Add a cache and measure the win

**Goal:** Prove with numbers that caching dependencies is worth it — and see when the cache misses.

**Steps:**

```bash
# Simulate: cold install vs warm cache, three runs each.
python3 - <<'PY'
import random
random.seed(7)
cold = [random.uniform(320, 380) for _ in range(3)]   # seconds, fresh download
warm = [random.uniform(25, 45) for _ in range(3)]     # seconds, cache hit
print(f"Cold installs: {[round(x) for x in cold]}s  avg {sum(cold)/3:.0f}s")
print(f"Warm (cached): {[round(x) for x in warm]}s  avg {sum(warm)/3:.0f}s")
print(f"Saved per run: ~{sum(cold)/3 - sum(warm)/3:.0f}s  (~{100*(1 - (sum(warm)/3)/(sum(cold)/3)):.0f}%)")
print("-> Cache key rule: lockfile hash in the key, so a dep change busts the cache.")
print("   Restore-keys give a partial hit; a lockfile change means a full reinstall.")
PY
```

**Expected output:** Cached installs run in ~35 seconds instead of ~350 — a ~90% saving per run, with the lockfile hash as the cache key so dependency changes bust it correctly.

**Why it matters:** This is Q5 and Q6 made concrete — caching is the cheapest speed in the pipeline, and the cache key is the whole technique.

---

## Exercise 5: Shard a test suite into parallel jobs

**Goal:** Split a 20-minute suite across four runners and watch the wall-clock time collapse.

**Steps:**

```bash
# Split 200 tests into 4 shards by hash; each runner takes one shard.
python3 - <<'PY'
tests = [f"test_{i:03d}" for i in range(200)]
shards = {i: [] for i in range(4)}
for t in tests:
    shards[hash(t) % 4].append(t)
for i, s in shards.items():
    print(f"Shard {i}: {len(s)} tests  (~{len(s) * 6 // 60} min at 6s/test)")
print("Wall clock: ~5 min (4 shards in parallel) vs ~20 min serial.")
print("-> Rule: shard by hash so the split is stable; a flaky shard still")
print("   reports which shard failed, so the failure stays debuggable.")
PY
```

**Expected output:** Four shards of ~50 tests each, ~5 minutes wall-clock instead of ~20 — and the split is stable by hash so failures stay attributable.

**Why it matters:** This is Q8 made concrete — fast means parallel, not skipped: the same tests run, just on four runners at once.

---

## Exercise 6: Quarantine a flaky test

**Goal:** Move a flaking test out of the blocking suite without losing track of it.

**Steps:**

```bash
# Mark the flake, run the blocking suite without it, run quarantine separately.
cat > test_checkout.py <<'EOF'
import pytest

@pytest.mark.flaky(reason="fails ~1 in 20 on slow runners; owner: @you, due Friday")
def test_payment_retry_timing():
    assert True  # the real test flakes on timing; quarantined, not deleted

def test_cart_total():
    assert 2 + 2 == 4
EOF
python3 -m pytest test_checkout.py -m "not flaky" -q 2>&1 | tail -2
python3 -m pytest test_checkout.py -m "flaky" -q 2>&1 | tail -2
echo "-> Blocking suite: green means real. Quarantine: tracked, owned, fixed or deleted."
```

**Expected output:** The blocking suite passes with the flake excluded; the quarantine suite runs the flaky test separately with its owner and deadline attached.

**Why it matters:** This is Q7 made concrete — quarantine with an owner and a deadline, because auto-retry teaches the team that red is normal.

---

## Exercise 7: Add a production deploy gate

**Goal:** Wire a manual approval plus a scan gate into a deploy workflow — and show what happens when the scan fails.

**Steps:**

```bash
cat > .github/workflows/deploy.yml <<'EOF'
# Deploy gate: scan must pass, then a human approves production.
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - run: echo "trivy image --severity CRITICAL --exit-code 1 app:latest"
  deploy-prod:
    needs: scan
    environment: production   # <- approval rule lives on this environment
    steps:
      - run: echo "deploy runs only after scan passes AND an approver clicks approve"
EOF
echo "Gate 1 (automated): critical vulnerability -> pipeline stops, no deploy."
echo "Gate 2 (human): approver sees diff + test results + blast radius before clicking."
echo "-> The platform enforces the gate; a team cannot skip it by editing their workflow."
```

**Expected output:** A two-gate deploy — automated scan, then human approval — with the approval tied to the environment so the platform enforces it.

**Why it matters:** This is Q10 made concrete — the pipeline stops the bad deploy, not the person watching the dashboard after it.

---

## Exercise 8: Roll out a pipeline change in waves

**Goal:** Version the shared template and roll v4 out to services in waves, with a one-line rollback.

**Steps:**

```bash
python3 - <<'PY'
# Staged rollout of template v4 across 200 services.
services = [f"svc-{i:03d}" for i in range(200)]
waves = {"wave 1 (canary)": services[:1], "wave 2": services[1:11],
         "wave 3": services[11:51], "wave 4 (rest)": services[51:]}
for name, wave in waves.items():
    print(f"{name}: {len(wave)} services -> pin v4, watch a day, then next wave")
print("-> Rollback is a one-line change: v4 -> v3 in the service's workflow file.")
print("   Never roll from main: one bad commit to an unversioned template")
print("   breaks 200 pipelines at once, with no version to roll back to.")
PY
```

**Expected output:** Four waves — 1, 10, 40, then the rest — each watched for a day, with rollback as a one-line pin change back to v3.

**Why it matters:** This is Q9 made concrete — a pipeline change is a production change, so it gets a canary and a rollback like one.

---

## Exercise 9: Reproduce a CI-only failure locally

**Goal:** Take a failure that only happens in CI and reproduce it in the pipeline's own container on your laptop.

**Steps:**

```bash
# The test passes on your laptop, fails in CI. Run CI's exact environment.
docker run --rm -v "$PWD:/work" -w /work node:20 \
  sh -c "npm ci && npm test" 2>&1 | tail -5 || true
echo "-> If it fails here too, you have the bug (same image, same commands)."
echo "   If it passes, diff the environments: node version, env vars,"
echo "   available memory (2-core runner vs 16-core laptop), and the clock."
echo "   Classic culprits: time-dependent tests, test-order dependence, OOM on small runners."
```

**Expected output:** Either the failure reproduces in the container — and you have the bug — or it passes, and the checklist points at versions, env vars, memory, or the clock.

**Why it matters:** This is Q12 made concrete — "works on my machine" is a real debugging problem, and the container is how you close the gap.
