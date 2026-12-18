# Contract Testing & Consumer-Driven Contracts in Production Interview Preparation Guide

*How to Answer Contract Testing Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Why Contracts Exist](#why-contracts-exist)
2. [How Consumer-Driven Contracts Work](#how-consumer-driven-contracts-work)
3. [Running It in Production](#running-it-in-production)

---

## Why Contracts Exist

### Q1: What problem does contract testing actually solve?

**How to Answer:**

"When two services talk over HTTP, the real agreement is whatever the consumer actually reads — a few fields, a status code, an error shape. Unit tests don't check that agreement, and full end-to-end tests check it too slowly and too flakily. Contract testing records what the consumer expects and replays it against the provider in CI, so a breaking change fails a build instead of a customer request. My line: it tests the seam between services, not the services themselves."

**Key Point:** "Contract tests verify the agreement between services, fast, in CI — before deploy."

---

### Q2: How is this different from integration and end-to-end tests?

**How to Answer:**

"An integration test runs my code against a real-ish dependency, and an E2E test runs the whole system like a user. Both are valuable, but they need environments, seeded data, and time, so they run late and flake often. A contract test needs neither service running at the same time — the consumer writes its expectations once, and the provider verifies them alone. I keep all three, but contracts give me the earliest, cheapest signal that an API change breaks someone."

**Key Point:** "Contracts run without both services up — earliest signal, least flake."

---

### Q3: What does "consumer-driven" mean, and why that direction?

**How to Answer:**

"It means the consumer writes the contract, not the provider. The provider might return forty fields, but my checkout service only reads three, so only those three are in my contract. That frees the provider to change the other thirty-seven without breaking my build. If the provider wrote the contract instead, it would just describe everything it already does, including parts nobody uses. My line: the consumer declares what it depends on, and only that is protected."

**Key Point:** "Consumers declare what they actually use; everything else stays free to change."

---

### Q4: When is contract testing overkill?

**How to Answer:**

"If one team owns both sides and deploys them together, a shared type or a monorepo schema check is honestly enough. It's also wasted on a stable internal API that changes twice a year. Contract testing earns its keep when many teams deploy independently and nobody can hold all the consumers in their head. I reach for it when 'who else uses this endpoint?' has no quick answer. My line: independent deploys are what make contracts pay."

**Key Point:** "Use contracts when teams deploy independently; skip them when one team ships both sides."

---

## How Consumer-Driven Contracts Work

### Q5: Walk me through how Pact works end to end.

**How to Answer:**

"On the consumer side, my test runs against a mock provider and records each interaction — request, expected response — into a pact file, which is just JSON. That file gets published to a broker, usually Pact Broker or PactFlow. On the provider side, CI pulls the pact, replays each request against the real service with test data set up, and checks the response matches. If it matches, the result is published back to the broker so both sides can see it."

```bash
# consumer CI: run tests, publish the pact
npm test && npx pact-broker publish ./pacts \
  --consumer-app-version "$GIT_SHA" --branch "$GIT_BRANCH"

# provider CI: verify every consumer pact, publish results
npx pact-provider-verifier --provider orders-api \
  --pact-broker-url "$PACT_BROKER_URL" --publish-verification-results
```

**Key Point:** "Consumer records expectations as JSON; provider replays them in its own CI."

---

### Q6: What are provider states, and why do they matter?

**How to Answer:**

"A provider state is the setup behind an interaction — 'an order with id 42 exists' or 'the user has no orders'. Without it, the provider replaying 'GET /orders/42' gets a 404 and the verification fails for the wrong reason. I implement a small state-handler endpoint in test mode that seeds exactly that data before each interaction. The trap is letting states grow into a second database fixture system. My line: states describe the scenario, they don't recreate production."

**Key Point:** "Provider states seed the scenario so verification tests the contract, not missing data."

---

### Q7: How do matchers keep contracts from being brittle?

**How to Answer:**

"If my contract pins exact values — this id, this timestamp, this price — it breaks on every harmless change. Matchers say 'an integer greater than zero' or 'a string like this format' instead of one literal value. So the contract checks shape and type, which is what my code actually depends on. I still pin exact values where the value is the meaning, like a status field equal to 'paid'. My line: match the shape loosely, pin the meaning exactly."

```json
{
  "id": { "match": "integer" },
  "status": "paid",
  "createdAt": { "match": "timestamp", "format": "yyyy-MM-dd'T'HH:mm:ss" }
}
```

**Key Point:** "Type and format matchers for shape; exact values only where meaning lives."

---

### Q8: How does this work for events and message queues, not just HTTP?

**How to Answer:**

"For events, the contract is the message body the consumer can handle — an OrderPlaced event with these fields and types. The consumer records the message it expects, and the provider verifies it can produce a message matching that shape, usually by calling the code that builds the event. No broker or queue needs to run for either side. This matters because event schemas break consumers silently — there's no status code to notice. My line: events need contracts even more, because failures are invisible."

**Key Point:** "Message contracts verify event shape without a running queue — where breakage is silent."

---

## Running It in Production

### Q9: What is can-i-deploy, and how do you use it in a pipeline?

**How to Answer:**

"can-i-deploy asks the broker one question: has this exact version of my service been verified against the versions of its partners that are currently in production? If yes, the pipeline proceeds; if the verification is missing or failed, it blocks. I record deployments and releases in the broker so it knows what's actually live, not just what was built. That turns 'we think it's compatible' into a checked fact at deploy time. My line: compatibility is a query, not a hope."

```bash
npx pact-broker can-i-deploy \
  --pacticipant orders-api --version "$GIT_SHA" \
  --to-environment production
# exit 0 = safe to deploy, non-zero = blocked
```

**Key Point:** "can-i-deploy gates releases on verified compatibility with what's live."

---

### Q10: A provider verification fails. What do you do?

**How to Answer:**

"First I check whether the provider actually broke something the consumer uses, or whether the contract itself is wrong or stale. If it's a real break, the provider either reverts, or ships the change additively — new field alongside the old — until consumers migrate. If the consumer no longer needs that interaction, they update the pact and republish. What I never do is delete the failing test to make CI green. My line: a red verification is a conversation between two teams, with evidence."

**Key Point:** "Fix the break, migrate additively, or update the pact — never just delete the test."

---

### Q11: How do contracts fit with API versioning and OpenAPI schemas?

**How to Answer:**

"They solve different halves. OpenAPI describes what the provider offers; a contract describes what a specific consumer relies on. Schema checks catch malformed responses, but they can't tell me that removing a field breaks the mobile app from three releases ago — the contract can. For versioning, contracts let me evolve one version additively for longer, because I can see exactly who depends on what. My line: schemas describe the offer, contracts describe the dependence."

**Key Point:** "OpenAPI = what provider offers; contract = what each consumer depends on."

---

### Q12: What goes wrong with contract testing at scale?

**How to Answer:**

"Three things, mostly. Contracts rot when consumers publish pacts but providers stop verifying them, so I make verification a required CI check, not a nightly job. Brokers fill with stale versions, so I record deployments and prune anything not live or recent. And teams write contracts that mirror the whole response, which brings back the brittleness — I review pacts like code and keep them minimal. My line: a contract nobody verifies is just documentation with extra steps."

**Key Point:** "Verify in every provider CI run, prune stale versions, keep pacts minimal."

---
