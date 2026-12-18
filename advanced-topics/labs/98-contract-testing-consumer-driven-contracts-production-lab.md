# Contract Testing & Consumer-Driven Contracts in Production — Hands-On Lab

Nine drills that turn contract-testing answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Node.js 18+ and Docker. Everything runs on localhost — nothing touches production.

```bash
mkdir -p /tmp/pact-lab && cd /tmp/pact-lab
npm init -y && npm install --save-dev @pact-foundation/pact
```

---

## Exercise 1: Write a consumer test and generate a pact

**Goal:** See a pact file being born from a consumer test (Q3, Q5).

**Steps:** Write a small consumer that fetches an order, then a Pact test with one interaction: `GET /orders/42` returns `{ id: 42, status: "paid" }`. Run it.

```bash
npx jest consumer.test.js
cat pacts/checkout-orders-api.json | head -40
```

**What you should see:** A JSON pact file recording the request, the expected response, and the consumer/provider names.

**Why it matters:** "The consumer declares what it depends on" stops being a slogan — you wrote the declaration.

---

## Exercise 2: Break the provider and watch verification fail

**Goal:** Feel the red build that saves a deploy (Q1, Q10).

**Steps:** Write a tiny provider returning `{ id: 42, state: "paid" }` — note `state`, not `status`. Run provider verification against the pact from Exercise 1.

**What you should see:** Verification fails, naming the missing `status` field. Rename it back and verification passes.

**Why it matters:** This is the exact moment contract testing earns its keep — in CI, not in a customer request.

---

## Exercise 3: Add provider states

**Goal:** Seed scenarios instead of hoping data exists (Q6).

**Steps:** Add a state "an order with id 42 exists" to the interaction, and a state handler in the provider that inserts that order into an in-memory store before verification. Add a second interaction: "no orders exist" returns an empty list.

**What you should see:** Both interactions verify against the same provider, each with its own seeded scenario.

**Why it matters:** You can explain states as scenario setup, not a second fixture system.

---

## Exercise 4: Replace exact values with matchers

**Goal:** Make the contract check shape, not literals (Q7).

**Steps:** Change the pact expectation to `integer()` for `id` and a timestamp matcher for `createdAt`, keeping `status: "paid"` exact. Change the provider to return a different id and timestamp.

**What you should see:** Verification still passes — shape matched, meaning pinned. Change `status` to `"PAID"` and it fails.

**Why it matters:** "Match the shape loosely, pin the meaning exactly" becomes something you watched happen.

---

## Exercise 5: Run a Pact Broker locally

**Goal:** Publish pacts somewhere both sides can see (Q5).

**Steps:** Start the broker with Docker, publish the consumer pact, and open the broker UI.

```bash
docker run -d --name pact-broker -p 9292:9292 \
  -e PACT_BROKER_DATABASE_URL=sqlite:///tmp/pact_broker.sqlite3 \
  pactfoundation/pact-broker
npx pact-broker publish ./pacts \
  --consumer-app-version 1.0.0 --branch main \
  --broker-base-url http://localhost:9292
```

**What you should see:** The consumer, provider, and their pact listed in the broker UI at `http://localhost:9292`.

**Why it matters:** The broker is the shared memory that makes can-i-deploy possible.

---

## Exercise 6: Verify from the broker and record the result

**Goal:** Close the loop — provider results visible to the consumer (Q5, Q9).

**Steps:** Point provider verification at the broker instead of the local pact file, with result publishing on.

```bash
PACT_BROKER_URL=http://localhost:9292 npm run verify:provider
```

**What you should see:** The broker UI now shows a green verification result against the consumer's pact version.

**Why it matters:** Both teams read the same compatibility fact instead of asking each other in chat.

---

## Exercise 7: Gate a deploy with can-i-deploy

**Goal:** Turn compatibility into a pipeline check (Q9).

**Steps:** Record the provider version as deployed to production in the broker, then run can-i-deploy for a new consumer version that has no verification yet.

```bash
npx pact-broker can-i-deploy --pacticipant checkout \
  --version 1.1.0 --to-environment production \
  --broker-base-url http://localhost:9292; echo "exit: $?"
```

**What you should see:** Non-zero exit — deploy blocked. Verify the new version, re-run, and it passes.

**Why it matters:** You can describe the gate from experience, including what unblocks it.

---

## Exercise 8: Contract-test an event, not an HTTP call

**Goal:** Protect a message shape with no queue running (Q8).

**Steps:** Write a message pact: the consumer expects an `OrderPlaced` event with `orderId` (integer) and `totalPaise` (integer). On the provider side, verify the function that builds the event produces a matching message.

**What you should see:** A message pact in the broker, verified without Kafka, RabbitMQ, or any broker process.

**Why it matters:** Event breakage is silent in production; this drill shows the cheap way to catch it.

---

## Exercise 9: Evolve the API additively under contract protection

**Goal:** Change the provider safely while consumers migrate (Q10, Q11).

**Steps:** Rename `totalPaise` to `amountPaise` the safe way: provider returns both fields, consumer updates its pact to the new field, verification passes, then remove the old field and verify again. Also try removing it in one step and watch verification fail first.

**What you should see:** The one-step removal fails verification; the additive path stays green at every stage.

**Why it matters:** This is expand-and-contract for APIs — the answer interviewers want for "how do you change an API safely?"
