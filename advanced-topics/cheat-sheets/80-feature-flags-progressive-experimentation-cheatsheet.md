# Feature Flags & Progressive Experimentation — Cheat Sheet

## Flag types

| Type | Returns | Use when |
|---|---|---|
| Boolean | on / off | Simple gate or kill switch — a new button, a risky call |
| Multivariate | a value (string/number) | Code needs a value — pricing tier, algorithm choice |
| Targeting | value per audience | Who sees it matters — internal users, 5% in India, enterprise plan |

Booleans switch things on or off, multivariate flags return a value, and targeting flags decide who sees what.

## How evaluation works

| Piece | What it does |
|---|---|
| Flag service | Stores rules, pushes updates to SDKs |
| SDK | Caches rules locally, evaluates in microseconds — no network call per request |
| Context | user ID, plan, region, device — targeting rules are conditions on this |
| Flip | A config push to the SDK, not a deploy — takes effect in seconds |

The SDK caches flag rules locally and evaluates against the request context.

## Flags vs config

| | Feature flag | Configuration |
|---|---|---|
| Answers | Who gets the new behaviour? | How does the system run? |
| Changes | Constantly, during releases | Rarely, by operators |
| Lifecycle | Born to die — remove after full rollout | Lives forever |

Config is how the system runs; flags decide who sees the new thing and are born to be deleted.

## Percentage rollout

| Step | Audience | Check before proceeding |
|---|---|---|
| 1% | Smallest real slice | Error rate, latency, business metric vs control |
| 5% → 25% → 50% | Growing slices | Same metrics at every step |
| 100% | Everyone | Hold a full week, then file the cleanup ticket |

Bucketing is deterministic: hash(user ID + flag key) — the same user stays in the same bucket. Roll back by turning the dial down.

## Kill switch checklist

- Sits in front of every risky dependency before it ships
- Default state is the safe path — off means fallback, not crash
- Named explicitly in the on-call runbook
- Flipped first during an incident, debugged second

## Flag debt rules

- Every flag gets an owner, a creation date and an expiry/review date at birth
- Weekly stale-flag report: flags at 100% for 30+ days are cleanup candidates
- Cleanup is a real ticket: remove flag, delete dead code, delete its tests
- A flag at 100% for 30 days is debt, not a feature

## Testing with flags

- Test the paths that ship: flag-on and flag-off for the flags that matter
- Set flag values explicitly in tests — never depend on live flag state
- Integration-test the combinations that interact (pricing flag × checkout flag)
- The 1% rollout is the last test, with a tiny blast radius

## Choosing a flagging system

| Option | Trade-off |
|---|---|
| Managed vendor (e.g. LaunchDarkly) | Targeting + analytics out of the box; costs money, depends on their service — check offline evaluation first |
| Open source (e.g. Unleash) | Full control, no per-seat bill; you run the server, DB and upgrades |
| OpenFeature | Vendor-neutral API, not a service — swap providers without rewriting code |
| Homegrown | Fine for one boolean; once you need targeting and audit logs, you're rebuilding a product |

## Experiment guardrails

- Primary metric: the one you hope improves (e.g. checkout completion +2%)
- Guardrail metrics: the ones that must not get worse (error rate, p95 latency)
- Sample size and duration set before launch (e.g. 20,000/arm, 7 full days)
- Stop rule set before launch — never stop early because the numbers look good

## Rollout runbook (one page)

Dark → internal users → 1% → 10% → 50% → 100% → cleanup in 7 days. Every step names its gate and its rollback. The flag comes out the week after, not the year after.
