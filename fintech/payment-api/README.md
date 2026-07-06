# P1 — Idempotent Payment API

> Spring Boot · JWT · Idempotency · Redis · PostgreSQL · Flyway · JUnit

Part of the [Java System Design Portfolio](../../README.md).

---

## What this project covers

| Concept | Implementation |
|---------|---------------|
| Idempotency | UUID key in `Idempotency-Key` header → Redis TTL store |
| JWT Auth | Spring Security filter chain, stateless, no session |
| Database | PostgreSQL + Flyway migrations |
| Testing | JUnit 5, Mockito, @SpringBootTest integration test |
| Containerisation | Multi-stage Dockerfile, docker-compose |

## Interview questions this answers

- "How do you make a payment API idempotent?"
- "Walk me through JWT authentication end to end in Spring Security"
- "What is the difference between @WebMvcTest and @SpringBootTest?"
- "How do you handle global exception handling in Spring Boot?"

## How to run

```bash
# With Docker
docker-compose up postgres redis
mvn spring-boot:run

# Or full stack
cd ../
docker-compose up payment-api
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/login` | Get JWT token |
| POST | `/payments` | Submit payment (requires `Idempotency-Key` header) |
| GET | `/payments/{id}` | Get payment by ID |
| GET | `/payments` | List payments (paginated) |
| GET | `/actuator/health` | Health check |
| GET | `/actuator/prometheus` | Prometheus metrics |

## Key design decisions

**Idempotency key flow:**
1. Client generates UUID, sends in `Idempotency-Key` header
2. Service checks Redis — if key exists, returns cached response immediately
3. If new key, process payment → store result in Redis (TTL 24h) → return response
4. Duplicate request within 24h returns same response, no double processing

**JWT flow:**
1. POST `/auth/login` → returns access token (15 min) + refresh token (7 days)
2. Client sends `Authorization: Bearer <token>` on every request
3. `JwtAuthenticationFilter` validates token → sets `SecurityContext`
4. No session, fully stateless
