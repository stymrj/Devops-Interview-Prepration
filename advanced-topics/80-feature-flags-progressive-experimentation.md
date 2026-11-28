# Feature Flags & Progressive Experimentation at Scale Interview Preparation Guide

*How to Answer Feature Flag Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Flag Fundamentals](#flag-fundamentals)
2. [Rollouts & Targeting](#rollouts--targeting)
3. [Flags in Incidents & Testing](#flags-in-incidents--testing)
4. [Experimentation & Scale](#experimentation--scale)
5. [Feature Flags in Production](#feature-flags-in-production)

---

## Flag Fundamentals

### Q1: What is a feature flag, and why do teams actually use them?

**How to Answer:**

"I'd say a feature flag is a runtime switch in your code that decides which path runs — new feature or old — without a new deploy. The big win is decoupling deploy from release: I can merge code to main on Monday, deploy it on Tuesday, and turn it on for real users on Friday, or never. It also means I can roll out to 1% of users first, and if something breaks, I flip it off in seconds instead of rolling back a whole release. My line: flags turn a release from a big-bang event into a dial I can turn slowly — and turn back just as fast."

**Key Point:** "Flags decouple deploy from release — merge Monday, deploy Tuesday, switch on Friday, and switch off in seconds if it breaks."

---

### Q2: Boolean, multivariate and targeting flags — what are the types, and when do you use each?

**How to Answer:**

"I'd break it into three kinds. Boolean flags are on or off — the classic kill switch or a simple feature gate, like a new checkout button. Multivariate flags return a value, not just true or false — like which pricing tier a user sees, or which of three recommendation algorithms to run. Targeting flags add rules on top — this flag is on for internal users, or for 5% of users in India, or for everyone on the enterprise plan. My line: booleans for on/off, multivariate when the code needs a value, and targeting when who sees it matters as much as whether it's on."

**Key Point:** "Booleans switch things on or off, multivariate flags return a value, and targeting flags decide who sees what."

---

### Q3: How does flag evaluation actually work under the hood?

**How to Answer:**

"I'd explain it as a lookup at runtime. The app has an SDK that asks: for this flag, this user, this context — what's the value? The SDK usually holds a cached copy of the flag rules locally, so evaluation is a local decision in microseconds, not a network call per request. The flag service pushes rule updates to the SDK, and the SDK re-evaluates — that's why flipping a flag can take effect in seconds without a deploy. The context matters — user ID, plan, region, device — because targeting rules are just conditions on that context. My line: the SDK caches the rules locally and evaluates against the request context, so a flag flip is a config push, not a code deploy."

```javascript
// Evaluation is local and fast — the SDK caches flag rules, the app just asks.
const showNewCheckout = await client.getBooleanValue('new-checkout', false, {
  targetingKey: user.id, plan: user.plan, region: user.region
});
```

**Key Point:** "The SDK caches flag rules locally and evaluates against the request context — a flip is a config push, not a deploy."

---

### Q4: Feature flags vs configuration — aren't they the same thing?

**How to Answer:**

"I'd say they look alike but they answer different questions. Config is about how the system behaves — timeouts, pool sizes, endpoints — and it usually changes rarely and by operators. Feature flags are about who gets what behaviour, and they change constantly as part of the release process. The other difference is lifecycle: config tends to live forever, while a flag is born to die — once the feature is fully rolled out, the flag should be removed. My line: config is how the system runs, flags are who sees the new thing — and a flag that never gets cleaned up is just config with extra steps."

**Key Point:** "Config is how the system runs and lives forever; flags decide who sees the new thing and are born to be deleted."

---

## Rollouts & Targeting

### Q5: How do you roll out a feature safely with flags — what's the percentage rollout pattern?

**How to Answer:**

"I'd describe it as turning the dial in steps with a check at each one. Start at 1% of users and watch the error rate, latency and business metrics against the control group for an hour or a day. If it's clean, go to 5%, then 25%, then 50%, then 100% — and at every step the same rule: if a metric moves the wrong way, stop and roll the percentage back, don't debug forward on live traffic. The trick is consistent bucketing — the same user must land in the same bucket every time, so I hash the user ID, not randomise per request. My line: small steps, same users each time, metrics at every step — and the rollback is just turning the dial back down."

**Key Point:** "Roll out in small steps with metrics at each one, bucket users by hashing their ID, and roll back by turning the dial down."

---

### Q6: What is a kill switch, and how is it different from a normal flag?

**How to Answer:**

"I'd say a kill switch is a flag whose whole job is to save you during an incident. A normal flag gates a feature's rollout; a kill switch sits in front of something risky — a new third-party call, a heavy query, an experimental integration — and its default state is safe. When the pager goes off, the first move is flipping the kill switch, not debugging, because it buys you a stable system in seconds while you investigate. The rule I follow: every risky dependency gets a kill switch before it ships, and the on-call runbook names the flag explicitly. My line: a kill switch is the flag you flip when you're too busy firefighting to think — so it has to exist before the fire."

**Key Point:** "A kill switch is the flag you flip while firefighting — it must exist before the incident, and the runbook must name it."

---

### Q7: Sticky bucketing and consistent targeting — why does the same user need the same flag value every time?

**How to Answer:**

"I'd say because flipping a user between versions mid-session is how you create bugs that don't exist in either version. If a user sees the new checkout at 10am and the old one at 10:05, their cart state, their cached pages and their expectations all disagree — and the bug report will be impossible to reproduce. So bucketing is deterministic: hash the user ID with the flag key, and that hash decides the bucket forever, until the percentage changes. When the percentage grows, some users move buckets — that's expected — but at any given percentage, each user is stable. My line: hash the user ID, not the request — stable bucketing is what makes a percentage rollout actually testable."

**Key Point:** "Hash the user ID so each user stays in one bucket — random per-request assignment creates bugs that exist in neither version."

---

## Flags in Incidents & Testing

### Q8: What is flag debt, and how do you keep it from taking over the codebase?

**How to Answer:**

"I'd say flag debt is what happens when flags ship but never leave. Every old flag is an if-branch nobody remembers, a test matrix that doubles, and a config nobody dares to delete because nobody knows who still depends on it. The fix is process, not willpower: every flag gets an owner, a creation date, and an expiry or review date at birth — and a stale-flag report runs weekly showing flags older than, say, 30 days at 100%. Cleanup is a real task with a ticket, not a 'when we have time' item — you remove the flag, delete the dead code path, and the tests for it. My line: a flag is a loan with interest — if it has no owner and no expiry date, it's already debt."

**Key Point:** "Every flag needs an owner and an expiry date at birth — a flag at 100% for 30 days is debt, and cleanup is a real ticket."

---

### Q9: How do feature flags change testing — what's the matrix explosion problem?

**How to Answer:**

"I'd say flags multiply your test surface. With ten flags, there are a thousand possible combinations — and nobody can test them all, so you have to be deliberate. The approach I use: test the paths that actually ship — the flag-on path and the flag-off path for the flags that matter to that test — and use targeted integration tests for the combinations that interact, like a new pricing flag plus a new checkout flag. I also make tests flag-aware, setting flag values explicitly instead of depending on whatever the flag service returns that day. And the safety net is the rollout itself: a flag at 1% is a test in production with a tiny blast radius. My line: you can't test every combination, so test the ones that ship, make tests set their flags explicitly, and let the small rollout be the last test."

**Key Point:** "Ten flags means a thousand combinations — test the paths that ship, set flags explicitly in tests, and let the 1% rollout be the final test."

---

### Q10: OpenFeature, LaunchDarkly, Unleash, or homegrown — how do you pick a flagging system?

**How to Answer:**

"I'd start with what the team actually needs, not the feature list. A managed vendor like LaunchDarkly gives you targeting, analytics and audit trails out of the box, but it costs money and your flag evaluation depends on their service — so I check their SDK's local-evaluation and offline behaviour first. An open-source option like Unleash gives you control and no per-seat bill, but you run the server, the database and the upgrades. OpenFeature is different — it's a vendor-neutral API, not a flag service, so it lets you swap providers without rewriting code. Homegrown is fine for one boolean in a config file, but the moment you need targeting rules and audit logs, you're rebuilding a product. My line: use OpenFeature to stay portable, pick vendor or open-source on who runs it and what offline evaluation looks like — and never build your own once you need targeting."

```yaml
# OpenFeature keeps the code portable — the provider underneath can change.
# Example: evaluating a flag through the OpenFeature SDK, provider-agnostic.
# client.getBooleanValue("new-checkout", false, evaluationContext)
# Swap LaunchDarkly for Unleash later without touching this call.
```

**Key Point:** "OpenFeature keeps you portable — choose vendor or open-source on who runs it and how evaluation behaves offline, not on the feature list."

---

## Experimentation & Scale

### Q11: How do feature flags power A/B tests and experiments?

**How to Answer:**

"I'd say flags are the plumbing and the experiment is the question. The flag splits users into control and variant — the same stable bucketing as a rollout — and the experiment layer records who saw what, then compares a metric like conversion or latency between the groups. The part people get wrong is the guardrails: you don't just watch the metric you hope improves, you watch the metrics that must not get worse — error rate, p95 latency, checkout completion. And you decide the sample size and run duration before you start, because peeking at results daily and stopping when it looks good is how you ship a false win. My line: the flag does the split, the experiment watches the guardrails too, and the stop rule is set before the test starts — not when the numbers look nice."

**Key Point:** "Flags do the split, experiments compare against guardrails too, and the stop rule is set before the test starts."

---

## Feature Flags in Production

### Q12: Walk me through rolling out a new checkout flow to 100,000 users — end to end.

**How to Answer:**

"I'd start with the flag design: one multivariate flag, new-checkout, with a kill switch wired in front of the new payment call. I'd ship the code dark — flag off for everyone — and run the flag-off path through the normal pipeline. Then I'd enable it for internal users only for a week, so the team dogs-foods it and support sees real issues first. Then 1% of users, watching checkout completion, payment errors and p95 latency against the control group for a full business day. If clean, 10%, then 50%, holding each step long enough for the metrics to mean something. At 100% I'd keep the flag for a week — the safety net stays until I'm sure — then file the cleanup ticket: remove the flag, delete the old checkout code, delete the old tests. And I'd document the rollback at every step, which is just the percentage going back down. My line: dark first, internal users second, then 1% to 100% with metrics at every step — and the flag comes out the week after, not the year after."

**Key Point:** "Dark first, internal users second, then 1% to 100% with metrics at each step — and remove the flag the week after, not the year after."
