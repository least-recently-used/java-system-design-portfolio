# P2 — Kafka Payment Event Pipeline

> Kafka · Transactional Outbox · DLQ · EmbeddedKafka · At-least-once delivery

Part of the [Java System Design Portfolio](../../README.md). Extends [P1 — Payment API](../payment-api).

---

## What this project covers

| Concept | Implementation |
|---------|---------------|
| Transactional Outbox | Outbox table written atomically with payment in same DB transaction |
| Kafka producer | Relay scheduler reads outbox → publishes to `payment-events` topic |
| DLQ | Failed messages after 3 retries go to `payment-events.DLT` |
| Poison pill handling | Malformed message → DLQ, consumer does not crash |
| Testing | EmbeddedKafka for consumer tests, no running broker needed |

## Interview questions this answers

- "Walk me through the transactional outbox pattern — problem, solution, implementation"
- "How do you handle a poison pill message in Kafka?"
- "What is at-least-once delivery and how do you make your consumer idempotent?"
- "How do you test a Kafka consumer without a running broker?"
