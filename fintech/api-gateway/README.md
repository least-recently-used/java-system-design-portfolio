# P4 — API Gateway + Rate Limiter

> Spring Cloud Gateway · Redis token bucket · JWT validation · WebFlux

Part of the [Java System Design Portfolio](../../README.md).

---

## What this project covers

| Concept | Implementation |
|---------|---------------|
| API Gateway | Spring Cloud Gateway routing all traffic |
| Rate limiting | Redis-backed token bucket: 10 req/min per user |
| JWT validation | Validated at gateway — downstream services trust gateway |
| Request logging | Global filter: method, path, latency, status on every request |
| 429 response | `X-RateLimit-Remaining` + `Retry-After` headers |

## Routes

| Path | Upstream service |
|------|-----------------|
| `/payments/**` | payment-api:8080 |
| `/fraud/**` | fraud-service:8082 |
| `/actuator/**` | blocked externally |

## Interview questions this answers

- "What does an API gateway do and why do you need one?"
- "How do you implement rate limiting in a distributed system?"
- "How do you handle JWT validation across microservices?"
- "What is the token bucket algorithm and how does it differ from fixed window?"
