# SecurePay

A payments platform built to demonstrate a senior full-stack Java skill set end to end:
Spring Boot microservices, an Angular front end, OAuth2, Kafka events, PostgreSQL, Docker, Kubernetes, AWS and observability.
It is a **demonstration project**, not a production banking system. It is deliberately small, so every part can be read in a sitting.

## Run it

You need Docker. That is all.

```bash
docker compose up --build
```

The first build downloads dependencies and takes several minutes. Then open <http://localhost:4200>.

| Sign in as | Password   | Role     | What to try                                                       |
| ---------- | ---------- | -------- | ----------------------------------------------------------------- |
| `alice`    | `password` | customer | Account with €25,000. Send money to Bob: `IE78SECP90001700000002` |
| `bob`      | `password` | customer | Account with €500. Receives Alice's transfers                     |
| `olivia`   | `password` | officer  | **Approvals** page: transfers of €10,000 or more wait for her     |
| `audrey`   | `password` | auditor  | **Audit log** page: filter events, **Verify chain**               |

Other URLs: Keycloak admin <http://localhost:8180> (admin/admin) · Swagger UI <http://localhost:8081/swagger-ui.html> ·
Prometheus <http://localhost:9090> · Grafana <http://localhost:3000> (dashboard "SecurePay overview").

Scripted walk-through of the whole flow (needs `curl` and `jq`): `./scripts/demo.sh`

**Without Kubernetes:** nothing here needs it. The `k8s/` folder is for deploying to a cluster and is optional.

**Working on the code:** `docker compose up postgres kafka keycloak prometheus grafana`, then run the two services from your IDE
(JDK 21, Maven 3.9) and `cd web && npm install && npm start` (Node 22). Defaults point at the local containers.

## Architecture

```mermaid
flowchart LR
  B[Browser<br/>Angular + NgRx] -->|OIDC code flow + PKCE| KC[Keycloak]
  B -->|/api via nginx, Bearer JWT| P[payments-service]
  B -->|/api/v1/audit| A[audit-service]
  P -->|JWKS| KC
  A -->|JWKS| KC
  P --> PG1[(PostgreSQL<br/>payments)]
  P -->|outbox relay| K[[Kafka<br/>payments.events]]
  K --> A
  K -. poison messages .-> D[[payments.events.DLT]]
  A --> PG2[(PostgreSQL<br/>audit, append-only)]
  PR[Prometheus] -->|/actuator/prometheus| P
  PR --> A
  G[Grafana] --> PR
```

- **payments-service**: accounts, transfers, four-eyes approval, idempotency, transactional outbox.
- **audit-service**: consumes events, stores them in a SHA-256 hash chain, exposes search and chain verification.
- **web**: Angular 22 with standalone components, signals, NgRx (store and effects), lazy routes, runtime config.

## Tests

| Area                        | What                                                                                                                                            | How to run                                |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Domain and services         | `AccountTest`, `IbanGeneratorTest`, `TransferServiceTest` (idempotent replay, approval threshold, four-eyes, overdraft, ownership)              | `cd backend && mvn test`                  |
| API against real PostgreSQL | `TransferApiIT` (security, idempotency, approval flow, tenant isolation), `AuditServiceIT` (duplicates, append-only trigger) via Testcontainers | `cd backend && mvn verify` (needs Docker) |
| Audit chain                 | `ChainVerifierTest` (edit, delete, empty chain)                                                                                                 | `mvn test`                                |
| Front end                   | Store reducers and selectors, IBAN validation, form validity, auth interceptor (token only to our API), JWT decoding                            | `cd web && npm test`                      |

## Decisions and trade-offs

- **nginx, not an API gateway.** One same-origin entry point removes CORS and keeps services private. A gateway (Spring Cloud Gateway or an ALB with WAF) is the next step when you need rate limiting or token relay.
- **Internal transfers, EUR only.** Both accounts live in this system; no FX, no SEPA, no sanctions screening.
- **Money as `BigDecimal` / `NUMERIC(19,2)`** on the server. The browser receives JSON numbers; fine for display, but a real client should treat amounts as strings or integer cents.
- **Tokens in session storage**, the library default. A backend-for-frontend with HttpOnly cookies would be stronger.
- **Audit chain is tamper-evidence, not tamper-proof**; see ADR 003 for what it cannot detect.

## Known gaps

No ELK stack (logs are ECS JSON, ready to ship). `/actuator/prometheus` is unauthenticated, which is only acceptable behind a private network. No audience validation on tokens. No rate limiting. No contract tests between the two services. No end-to-end browser tests.

## Demo

https://github.com/user-attachments/assets/86407bdb-0651-400f-9eec-d967e0c662b8

