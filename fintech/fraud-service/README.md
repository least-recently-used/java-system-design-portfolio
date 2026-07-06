# P3 — Fraud Detection Microservice

> gRPC · Resilience4j · Circuit Breaker · Chaos endpoint · Actuator metrics

Part of the [Java System Design Portfolio](../../README.md).

---

## What this project covers

| Concept | Implementation |
|---------|---------------|
| gRPC server | `CheckFraud(PaymentRequest) → FraudResult` proto definition |
| Circuit breaker | Resilience4j — opens after 5 consecutive failures |
| Fallback | Configurable fail-open or fail-closed when circuit is open |
| Chaos endpoint | `GET /chaos/enable` — forces errors to trigger circuit breaker |
| Metrics | Resilience4j circuit breaker state exposed to Prometheus |

## Interview questions this answers

- "REST vs gRPC — when would you choose each?"
- "How does a circuit breaker work? Walk through the states."
- "What is your fallback strategy when a downstream service fails?"
- "How do you test resilience patterns in your services?"

## gRPC contract

```protobuf
service FraudService {
  rpc CheckFraud (FraudCheckRequest) returns (FraudCheckResponse);
}

message FraudCheckRequest {
  string payment_id = 1;
  string user_id    = 2;
  double amount     = 3;
  string currency   = 4;
}

message FraudCheckResponse {
  bool   is_fraudulent = 1;
  string reason        = 2;
  double risk_score    = 3;
}
```
