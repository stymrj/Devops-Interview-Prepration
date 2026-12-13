# Message Queues & Event-Driven Systems — Hands-On Lab

Nine drills that turn queue answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker and a scratch environment you can break safely. Nothing here touches production — fake messages only.

```bash
docker run -d --name queue-lab -p 5672:5672 -p 15672:15672 rabbitmq:3-management
# Management UI: http://localhost:15672 (guest / guest)
```

---

## Exercise 1: Produce and consume a message

**Goal:** See the basic producer → queue → consumer flow from Q1.

**Steps:**

```bash
pip install pika
python3 - <<'EOF'
import pika
conn = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
ch = conn.channel()
ch.queue_declare(queue='orders')
ch.basic_publish(exchange='', routing_key='orders', body='order-42 created')
print('published')
EOF
```

Then consume it with `basic_consume` and print the body.

**What you should see:** The message waits in the queue until a consumer reads it — producer and consumer never ran at the same time.

**Why it matters:** That decoupling is the whole answer to Q1; feel it once and you'll explain it easily.

---

## Exercise 2: Kill the consumer mid-work

**Goal:** Watch redelivery happen instead of message loss.

**Steps:** Publish 5 messages. Start a consumer that sleeps 10 seconds before acknowledging, then kill it mid-sleep. Restart the consumer.

**What you should see:** The unacknowledged message is redelivered to the new consumer. Nothing was lost, but the work may run twice.

**Why it matters:** This is at-least-once delivery (Q5) happening in front of you — and why consumers must be idempotent.

---

## Exercise 3: Make a consumer idempotent

**Goal:** Process the same message twice, change state once (Q6).

**Steps:** Write a consumer that records processed message ids in a local SQLite table with a primary key, inside the same transaction as updating a counter. Publish the same message id three times.

**What you should see:** The counter moves once; the other two deliveries are detected as duplicates and skipped.

**Why it matters:** The dedupe-record-plus-work transaction is the pattern interviewers probe for.

---

## Exercise 4: Build a dead-letter queue

**Goal:** Park a poison message instead of blocking the queue (Q8).

**Steps:** Declare a queue with `x-dead-letter-exchange` pointing at a DLQ. Publish one malformed message your consumer always rejects, plus five good ones. Reject the bad one without requeue.

**What you should see:** The five good messages process normally; the poison message lands in the DLQ.

**Why it matters:** One bad message must never stop the line — that's the DLQ's entire job.

---

## Exercise 5: Retry with exponential backoff and jitter

**Goal:** Feel the difference between instant retries and spread-out retries (Q9).

**Steps:** Write a consumer that fails the first 4 attempts for a message. Retry with delays of 1s, 2s, 4s, 8s, each plus a random jitter of up to 50%. Log the timestamps.

**What you should see:** Attempts spread out instead of hammering; with many consumers, jitter stops them retrying in sync.

**Why it matters:** Retry storms are a classic way to keep a recovering service down.

---

## Exercise 6: Ordering per key

**Goal:** See per-key ordering with parallel processing (Q7).

**Steps:** Publish interleaved status updates for orders A and B (`created`, `paid`, `shipped`) keyed by order id. Process with two consumers, routing each order to one consumer by hashing the key.

**What you should see:** Each order's updates stay in sequence, while A and B still process in parallel.

**Why it matters:** Order per entity, parallel across entities — the only ordering model that scales.

---

## Exercise 7: Watch lag grow and drain

**Goal:** Create backpressure and read the signals (Q10, Q11).

**Steps:** Publish 1,000 messages quickly while the consumer sleeps 100ms per message. Watch queue depth in the management UI. Then start three more consumers.

**What you should see:** Depth climbs while produce rate beats consume rate, then drains once consumers scale.

**Why it matters:** Lag/depth is the signal you alert and autoscale on — not CPU.

---

## Exercise 8: The outbox pattern on paper and in code

**Goal:** Eliminate the dual-write gap (Q4).

**Steps:** Create `orders` and `outbox` tables in SQLite. In one transaction, insert an order and its `order.created` outbox row. Write a relay loop that reads unsent outbox rows, publishes them, and marks them sent. Kill the relay mid-run and restart it.

**What you should see:** No order exists without its event; a killed relay simply resumes — possibly publishing a duplicate, which Exercise 3 already handles.

**Why it matters:** This is the answer that separates 'I've used queues' from 'I've run them safely.'

---

## Exercise 9: Break a schema, then fix it additively

**Goal:** Experience a breaking event change (Q12).

**Steps:** Publish `{"order_id": 42, "total": 1999}` and a consumer reading `total`. Rename the field to `total_cents` and watch the consumer fail. Then publish both fields, migrate the consumer, and only then drop the old field.

**What you should see:** The rename breaks readers instantly; the additive path breaks nothing.

**Why it matters:** Events are contracts — this drill makes the rule stick.
