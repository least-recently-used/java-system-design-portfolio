# Java System Design Portfolio

A collection of **13 production-grade projects** built in Java + Spring Boot, covering fintech payment systems and generic system design patterns.

Built as interview preparation for senior/lead backend engineering roles at financial services companies.

![CI](https://github.com/YOUR_USERNAME/java-system-design-portfolio/actions/workflows/ci.yml/badge.svg)

---

## Architecture Overview

The **Fintech System (P1–P5)** is a fully connected, runnable microservices platform:

```
Client
  └── API Gateway (P4) ── rate limiting, JWT validation, routing
        ├── Payment API (P1+P2) ── idempotency, Kafka outbox, REST
        │     └── Kafka ── event pipeline, DLQ, at-least-once delivery
        └── Fraud Service (P3) ── gRPC, circuit breaker, chaos endpoint

Observability (P5): Prometheus + Grafana + OpenTelemetry across all services
```

Run the entire fintech system with one command:
```bash
cd fintech
docker-compose up --build
```

---

## Project Index

### Part A — Fintech Projects

| # | Project | Key Concepts | Status |
|---|---------|-------------|--------|
| P1 | [Idempotent Payment API](./fintech/payment-api) | Spring Boot, JWT, Idempotency, Redis, PostgreSQL, Flyway, JUnit | 🔧 In progress |
| P2 | [Kafka Payment Event Pipeline](./fintech/kafka-pipeline) | Kafka, Transactional Outbox, DLQ, EmbeddedKafka tests | ⏳ Planned |
| P3 | [Fraud Detection Microservice](./fintech/fraud-service) | gRPC, Resilience4j, Circuit Breaker, Chaos endpoint | ⏳ Planned |
| P4 | [API Gateway + Rate Limiter](./fintech/api-gateway) | Spring Cloud Gateway, Redis token bucket, JWT validation | ⏳ Planned |
| P5 | [Observability Dashboard](./fintech/observability) | Prometheus, Grafana, OpenTelemetry, distributed tracing | ⏳ Planned |

### Part B — Generic System Design Projects

| # | Project | Key Concepts | Status |
|---|---------|-------------|--------|
| P6  | [Redis Cache Layer](./system-design/cache-layer) | Cache-aside, Write-through, Stampede prevention, Spring Cache | ⏳ Planned |
| P7  | [Real-time Notifications](./system-design/realtime-notifications) | WebSocket, SSE, Redis Pub/Sub, Redis Streams, Kafka fan-out | ⏳ Planned |
| P8  | [Rate Limiter from Scratch](./system-design/rate-limiter) | Token bucket, Sliding window, Redis Lua scripts, k6 load test | ⏳ Planned |
| P9  | [URL Shortener + Sharding](./system-design/url-shortener) | Snowflake ID, Consistent hashing, Redis caching, Kafka analytics | ⏳ Planned |
| P10 | [Search Service](./system-design/search-service) | Elasticsearch, Kafka CDC, CQRS, Inverted index, search_after | ⏳ Planned |
| P11 | [Kafka Streams Pipeline](./system-design/kafka-streams-pipeline) | Kafka Streams, Tumbling/Sliding windows, KStream, KTable | ⏳ Planned |
| P12 | [Leaderboard Service](./system-design/leaderboard-service) | Redis Sorted Sets, Time bucketing, Sharding, Real-time ranking | ⏳ Planned |
| P13 | [Distributed Job Scheduler](./system-design/distributed-job-scheduler) | SELECT FOR UPDATE SKIP LOCKED, Redlock, Leader election, Idempotent jobs | ⏳ Planned |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 21 |
| Framework | Spring Boot 3.x, Spring Security, Spring Cloud Gateway |
| Messaging | Apache Kafka, Kafka Streams |
| Databases | PostgreSQL, MongoDB, Redis |
| Service comms | gRPC (internal), REST (external) |
| Resilience | Resilience4j (circuit breaker, retry, bulkhead) |
| Observability | Prometheus, Grafana, OpenTelemetry, Spring Actuator |
| Search | Elasticsearch |
| Build | Maven |
| Containerisation | Docker, Docker Compose, Kubernetes manifests |
| CI/CD | GitHub Actions |

---

## How to Run

### Prerequisites
- Java 21
- Maven 3.9+
- Docker + Docker Compose

### Run the full fintech system
```bash
git clone https://github.com/YOUR_USERNAME/java-system-design-portfolio.git
cd java-system-design-portfolio/fintech
docker-compose up --build
```

### Run a single project
```bash
cd fintech/payment-api
mvn spring-boot:run
```

### Run all tests
```bash
mvn test --projects fintech/payment-api
```

---

## System Design Patterns Covered

| Pattern | Project |
|---------|---------|
| Idempotency (payment deduplication) | P1 |
| Transactional Outbox | P2 |
| Dead Letter Queue (DLQ) | P2 |
| Circuit Breaker | P3 |
| API Gateway | P4 |
| Rate Limiting (token bucket) | P4, P8 |
| Cache-aside / Write-through | P6 |
| Fan-out over WebSocket | P7 |
| Consistent Hashing | P9 |
| CQRS (DB write, Elasticsearch read) | P10 |
| Stream Processing with windowing | P11 |
| Distributed Locking (Redlock) | P13 |
| Leader Election | P13 |

---

## Interview Context

These projects were built to demonstrate production-grade Java backend engineering for senior roles at financial services companies. Each project is designed to directly answer common system design and technical interview questions — not as tutorials, but as working implementations of real patterns.

---

*Built with Java 21 · Spring Boot 3 · Apache Kafka · PostgreSQL · Redis · Docker*
