# P5 — Observability Dashboard

> Prometheus · Grafana · OpenTelemetry · Spring Actuator · Distributed tracing

Part of the [Java System Design Portfolio](../../README.md).

---

## What this project covers

| Concept | Implementation |
|---------|---------------|
| Metrics | Prometheus scraping all services via `/actuator/prometheus` |
| Dashboards | Grafana: payment TPS, error rate, P99 latency, Kafka consumer lag |
| Distributed tracing | OpenTelemetry — single trace ID across payment → fraud → notification |
| Circuit breaker visibility | Grafana panel showing breaker state in real time |
| Alerting | Kafka consumer lag > 1000 → Grafana alert fires |

## Dashboards

| Dashboard | Panels |
|-----------|--------|
| Payment System | TPS, error rate, P99 latency, payment status breakdown |
| Kafka Health | Consumer lag per topic, message rate, DLQ count |
| Circuit Breaker | State (closed/open/half-open), failure rate, call volume |
| Infrastructure | JVM heap, GC pause, DB connection pool, Redis hit/miss |

## Access

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9091 | — |
| Kafka UI | http://localhost:8090 | — |

## Interview questions this answers

- "How do you monitor a microservices system in production?"
- "What are the 3 pillars of observability?"
- "How would you debug a production performance issue?"
- "What metrics matter most for a payment system?"
