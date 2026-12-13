# Message Queues & Event-Driven Systems — Cheat Sheet

## Why a queue at all

| Direct call | Queue |
|---|---|
| Downstream down = you fail | Messages wait, nothing lost |
| Spike hits at full force | Consumer sets the pace |
| Immediate answer | Eventually — async work only |

## Queue vs pub/sub vs streaming

| Model | Who gets it | Kept after read? | Use for |
|---|---|---|---|
| Queue (SQS, RabbitMQ) | One consumer | No | Background jobs |
| Pub/sub (SNS) | Every subscriber | No | 'Something happened' |
| Streaming (Kafka) | Many, own offsets | Yes, retention window | Replay, multiple readers |

## Choosing a broker

| Pick | When |
|---|---|
| SQS | Reliable jobs on AWS, zero ops |
| RabbitMQ | Flexible routing, priorities, exchanges |
| Kafka | High-throughput streams, replay, per-key order |

## Delivery guarantees

| Guarantee | Meaning | Reality |
|---|---|---|
| At-most-once | May lose, never duplicate | Metrics only |
| At-least-once | Never lose, may duplicate | The real default |
| Exactly-once | Neither | Inside Kafka only; end-to-end = idempotent consumer |

## Idempotent consumer

- Stable message id on every event.
- Dedupe record + work in ONE transaction; conflict = duplicate, skip.
- Prefer naturally idempotent ops (set status, not increment).

## Ordering

- Order per key (order id, user id), parallel across keys.
- Kafka: same key → same partition. SQS FIFO: message group id.
- Retries and unkeyed scaling are where ordering breaks.

## Failure handling

| Mechanism | Rule |
|---|---|
| Retries | Exponential backoff + jitter, capped attempts |
| Poison message | Permanent failure → DLQ, don't retry forever |
| DLQ | Alert on depth, inspect, fix, redrive |
| Visibility timeout | Must exceed worst-case processing time |

## Outbox pattern

1. Business row + outbox event in one DB transaction.
2. Relay publishes outbox rows, marks sent.
3. At-least-once delivery → idempotent consumers still required.

## Operating signals

| Signal | Means | Action |
|---|---|---|
| Lag / depth rising | Produce > consume | Check per-message time, then scale |
| DLQ depth > 0 | Poison messages parked | Inspect, fix, redrive |
| One hot partition | Bad key choice | Re-key by a higher-cardinality entity |
| Consumer rebalance loop | Processing too slow / heartbeat missed | Tune timeouts, shrink batch |

## Schema rules

- Additive only: new optional fields OK.
- Rename / remove / retype = breaking.
- Schema registry compatibility check in CI.
- Breaking change = new version alongside old, migrate consumers.

## One-liners

- "A queue turns 'right now or fail' into 'eventually, at the consumer's pace.'"
- "Assume duplicates; make processing twice harmless."
- "A DLQ without an alert is a bin, not a safety net."
- "Synchronous for money, events for everything after."
