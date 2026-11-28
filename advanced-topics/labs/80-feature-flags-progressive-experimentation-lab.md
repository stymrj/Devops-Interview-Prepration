# Feature Flags & Progressive Experimentation — Hands-On Lab

Nine drills that turn flag answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

---

## Exercise 1: Ship a feature dark behind a boolean flag

**Goal:** A small app change merged and deployed with the new behaviour off for everyone — deploy and release visibly separated.

**Steps:**

```bash
# Add a boolean flag check around a new feature (here, a "new checkout" banner).
# Use an env var as the simplest flag store — the pattern is the same with any provider.
cat > flags.js <<'EOF'
const flags = { 'new-checkout': process.env.FLAG_NEW_CHECKOUT === 'true' };
module.exports = (name, fallback = false) => flags[name] ?? fallback;
EOF
node -e "const f = require('./flags'); console.log('new-checkout:', f('new-checkout'))"
FLAG_NEW_CHECKOUT=true node -e "const f = require('./flags'); console.log('new-checkout:', f('new-checkout'))"
```

**Expected output:** `false` with no env var, `true` with the env var set — same code, different behaviour, no redeploy.

**Why it matters:** This is Q1 made concrete — deploy and release are two different events once a flag sits between them.

---

## Exercise 2: Build a deterministic bucketing function

**Goal:** A hash-based bucketing function where the same user always lands in the same bucket at a given percentage.

**Steps:**

```bash
# Bucket users 0-99 by hashing user ID + flag key; stable across requests.
cat > bucket.js <<'EOF'
const crypto = require('crypto');
function bucket(userId, flagKey) {
  const h = crypto.createHash('sha256').update(`${flagKey}:${userId}`).digest('hex');
  return parseInt(h.slice(0, 8), 16) % 100;
}
for (const u of ['user-1', 'user-2', 'user-3']) console.log(u, bucket(u, 'new-checkout'));
console.log('user-1 again:', bucket('user-1', 'new-checkout'));
EOF
node bucket.js
```

**Expected output:** The same number for `user-1` both times — deterministic, not random per call.

**Why it matters:** This is Q7 — stable bucketing is what makes a percentage rollout testable instead of a coin flip per request.

---

## Exercise 3: Simulate a percentage rollout and watch the dial

**Goal:** A rollout script that moves 1% → 5% → 25% → 100% with a metric check (simulated error rate) at each step, aborting on regression.

**Steps:**

```bash
cat > rollout.js <<'EOF'
const crypto = require('crypto');
const bucket = (u, k) => parseInt(crypto.createHash('sha256').update(`${k}:${u}`).digest('hex').slice(0, 8), 16) % 100;
// Simulated error rate: clean until 25%, then a regression appears.
const errorRate = pct => (pct >= 25 ? 4.2 : 0.3);
for (const pct of [1, 5, 25, 50, 100]) {
  const users = Array.from({length: 1000}, (_, i) => `user-${i}`);
  const on = users.filter(u => bucket(u, 'new-checkout') < pct).length;
  const err = errorRate(pct);
  console.log(`${pct}% -> ${on} users on, error rate ${err}%`, err > 1 ? '-> ABORT, roll back to previous step' : '-> proceed');
  if (err > 1) break;
}
EOF
node rollout.js
```

**Expected output:** Clean at 1% and 5%, abort at 25% when the error rate jumps — the dial goes back down, not forward into debugging.

**Why it matters:** This is Q5 — the rollout is a dial with a check at every step, and the rollback is just turning it down.

---

## Exercise 4: Wire a kill switch into a risky dependency

**Goal:** A code path that calls a new third-party service only when the kill switch is on, with a safe fallback when it is off.

**Steps:**

```bash
cat > killswitch.js <<'EOF'
// Kill switch: when 'risky-recommendations' is off, fall back to the safe path.
function getRecommendations(user, flags) {
  if (!flags['risky-recommendations']) return { source: 'fallback', items: ['bestseller-1', 'bestseller-2'] };
  return { source: 'new-service', items: ['rec-a', 'rec-b'] };
}
console.log('switch off:', JSON.stringify(getRecommendations({}, {'risky-recommendations': false})));
console.log('switch on :', JSON.stringify(getRecommendations({}, {'risky-recommendations': true})));
EOF
node killswitch.js
```

**Expected output:** The fallback list when the switch is off, the new-service list when it is on — the off path is the safe default.

**Why it matters:** This is Q6 — the kill switch is the flag you flip while firefighting, so its off path must be safe by default.

---

## Exercise 5: Audit a codebase for flag debt

**Goal:** A stale-flag report for a sample repo: every flag, its age, and whether it is a candidate for cleanup.

**Steps:**

```bash
# Find flag usages and check which ones are still at 100% or fully rolled out.
mkdir -p flag-audit && cd flag-audit
cat > flags.json <<'EOF'
{"flags": [
  {"name": "new-checkout", "created": "2026-09-01", "rollout_pct": 100},
  {"name": "dark-mode", "created": "2026-11-20", "rollout_pct": 25},
  {"name": "legacy-search", "created": "2026-08-10", "rollout_pct": 100}
]}
EOF
python3 - <<'PY'
import json, datetime
data = json.load(open('flags.json'))
today = datetime.date(2026, 11, 28)
for f in data['flags']:
    age = (today - datetime.date.fromisoformat(f['created'])).days
    verdict = 'CLEANUP: at 100% for 30+ days' if f['rollout_pct'] == 100 and age > 30 else 'keep for now'
    print(f"{f['name']}: {age} days old, {f['rollout_pct']}% -> {verdict}")
PY
cd ..
```

**Expected output:** `new-checkout` and `legacy-search` flagged for cleanup; `dark-mode` kept — it is still rolling out.

**Why it matters:** This is Q8 — a weekly stale-flag report is how flag debt gets found before it owns the codebase.

---

## Exercise 6: Make a test flag-aware

**Goal:** A test that sets flag values explicitly instead of depending on whatever the flag service returns that day.

**Steps:**

```bash
cat > checkout.test.js <<'EOF'
// Bad: test depends on live flag state. Good: inject the flag value.
function checkoutTotal(items, flags) {
  const discount = flags['promo-10pct'] ? 0.9 : 1.0;
  return items.reduce((s, i) => s + i, 0) * discount;
}
const assert = require('assert');
assert.strictEqual(checkoutTotal([100, 50], {'promo-10pct': true}), 135);
assert.strictEqual(checkoutTotal([100, 50], {'promo-10pct': false}), 150);
console.log('both flag states tested explicitly — no live flag service needed');
EOF
node checkout.test.js
```

**Expected output:** Both assertions pass — the test controls the flag, the flag service never enters the picture.

**Why it matters:** This is Q9 — tests that depend on live flags are flaky by design; set the flag in the test.

---

## Exercise 7: Evaluate a flag with the OpenFeature SDK pattern

**Goal:** A provider-agnostic flag evaluation using the OpenFeature API shape, so the provider can be swapped without touching the call site.

**Steps:**

```bash
# OpenFeature (Node SDK): npm i @openfeature/server-sdk — then the call site is stable.
cat > openfeature-demo.js <<'EOF'
// The call site never names the provider — that is the point of OpenFeature.
const { OpenFeature } = require('@openfeature/server-sdk');
async function main() {
  const client = OpenFeature.getClient('checkout-service');
  const value = await client.getBooleanValue('new-checkout', false, {
    targetingKey: 'user-42', plan: 'pro', region: 'in'
  });
  console.log('new-checkout for user-42:', value);
}
main().catch(e => console.log('SDK not installed in this sandbox — the call shape is what matters:', e.message.slice(0, 80)));
EOF
node openfeature-demo.js
```

**Expected output:** Either the evaluated value or a clear install note — either way, the call site names no vendor.

**Why it matters:** This is Q10 — OpenFeature keeps you portable; the provider is a configuration choice, not a code change.

---

## Exercise 8: Design an experiment with guardrails

**Goal:** A written experiment plan for a flag split, with primary metric, guardrail metrics, sample size and a pre-set stop rule.

**Steps:**

```bash
cat > experiment-plan.md <<'EOF'
# Experiment: new-checkout vs old checkout
- Flag: new-checkout (50/50 split, sticky bucketing by user ID)
- Primary metric: checkout completion rate (expect +2%)
- Guardrail metrics: payment error rate (< 1%), p95 checkout latency (< 800ms)
- Sample: 20,000 users per arm, run 7 full days (covers weekday/weekend)
- Stop rule (set BEFORE launch): stop if payment errors exceed 1% for 1 hour,
  or if guardrails breach for 2 consecutive days. No peeking to stop early on a win.
- Cleanup: flag removed within 7 days of the decision, dead code path deleted.
EOF
cat experiment-plan.md
```

**Expected output:** A complete plan with the stop rule written before the test starts — not after the numbers look good.

**Why it matters:** This is Q11 — the stop rule and the guardrails are set before launch, or the experiment is just a guess.

---

## Exercise 9: Run a full rollout plan end to end

**Goal:** A one-page rollout runbook for a new feature: dark → internal → 1% → 10% → 50% → 100% → cleanup, with owners and rollback at each step.

**Steps:**

```bash
cat > rollout-runbook.md <<'EOF'
# Runbook: rollout of "new-checkout" to 100,000 users
| Step | Audience | Gate to proceed | Rollback |
|------|----------|-----------------|----------|
| 1. Dark | nobody | code merged, flag off, tests green | n/a |
| 2. Internal | employees only | dog-food 1 week, zero sev-2+ | flip off |
| 3. 1% | 1,000 users | errors < 1%, p95 < 800ms for 1 day | pct -> 0 |
| 4. 10% | 10,000 users | metrics clean for 1 business day | pct -> 1 |
| 5. 50% | 50,000 users | metrics clean, support quiet | pct -> 10 |
| 6. 100% | everyone | 1 full week clean | pct -> 50 |
| 7. Cleanup | — | ticket filed at 100%, flag + dead code removed in 7 days | — |
Owner: on-call platform engineer. Kill switch flag name in the runbook: new-checkout.
EOF
cat rollout-runbook.md
```

**Expected output:** A runbook where every step names its gate and its rollback — and the cleanup step is part of the plan, not an afterthought.

**Why it matters:** This is Q12 made concrete — a rollout is a plan with gates, owners and an exit, not a percentage you type in and hope about.
