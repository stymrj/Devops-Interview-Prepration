# Contract Testing & Consumer-Driven Contracts in Production — Cheat Sheet

## The one-liner

Contract tests verify the **agreement between services** in CI — consumer declares what it uses, provider proves it still works, nobody needs both services running.

## Pick the test type

| Test | Runs against | Catches | Cost |
|---|---|---|---|
| Unit | Nothing real | Logic bugs | Cheapest |
| Contract | Recorded expectations | Breaking API/event changes | Cheap, no env |
| Integration | Real-ish dependency | Wiring, queries, config | Medium |
| End-to-end | Whole system | User journeys | Slow, flaky |

## Consumer-driven, not provider-driven

- Consumer writes the contract: only the fields/status it **actually reads**.
- Provider can change everything else freely.
- Provider-written contracts just mirror the whole response — brittle, useless.

## Pact flow

1. Consumer test runs against a mock → records interactions → **pact file (JSON)**.
2. Pact published to **broker** (Pact Broker / PactFlow) with version + branch.
3. Provider CI pulls pacts, replays requests against the real service, publishes results.
4. Deploy gate: **can-i-deploy** checks verification against what's live in production.

## Provider states

- State = scenario setup: "an order with id 42 exists".
- Handler seeds exactly that data before each interaction (test mode only).
- Keep states small — scenario descriptions, not a production clone.

## Matchers

| Field kind | Matcher | Example |
|---|---|---|
| Shape only | type matcher | `integer()`, `string()` |
| Format | regex / timestamp | ISO-8601 `createdAt` |
| Meaning | exact value | `status: "paid"` |

Rule: match shape loosely, pin meaning exactly.

## Events / messages

- Contract = message body the consumer can handle.
- Provider verifies the code that **builds** the event; no queue runs.
- Matters most here: event breakage has no status code — it's silent.

## can-i-deploy

```bash
pact-broker can-i-deploy --pacticipant orders-api \
  --version "$GIT_SHA" --to-environment production
# exit 0 = verified against live partners; non-zero = blocked
```

- Record deployments/releases in the broker so "live" is a fact, not a guess.

## When verification fails

1. Real break? → revert, or ship **additively** (new field beside old) until consumers migrate.
2. Stale contract? → consumer updates and republishes the pact.
3. Never delete the failing test to go green.

## Contracts vs schemas vs versioning

| Tool | Answers |
|---|---|
| OpenAPI schema | What the provider offers |
| Contract | What each consumer depends on |
| Versioning | How long old shapes stay alive |

Contracts let one version evolve additively longer — you can see exactly who depends on what.

## At scale — the three failure modes

- **Rot:** providers stop verifying → make verification a required CI check.
- **Stale versions:** broker fills up → record deployments, prune what's not live/recent.
- **Bloated pacts:** whole-response contracts → review pacts like code, keep them minimal.

## When to skip it

- One team owns both sides and deploys together → shared types / schema check is enough.
- Stable internal API that rarely changes.
- Reach for contracts when teams deploy independently and "who uses this endpoint?" has no quick answer.
