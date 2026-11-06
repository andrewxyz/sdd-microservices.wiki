# Architecture

The complete document (with trade-offs, a risk register and a phased migration path) is
[ARCHITECTURE.md](https://github.com/andrewxyz/sdd-microservices/blob/master/ARCHITECTURE.md). This page is
the working summary.

## Style

A **microservices architecture** with an API gateway, a service registry and externalised configuration.
Services call each other **synchronously** for lookups and **asynchronously through events** for anything
that changes state.

| Pattern | Where |
|---|---|
| API gateway as the only entry point | `api-gateway`: JWT check, CORS, rate limits, correlation IDs, identity forwarded as headers |
| Reverse proxy for the SPA | nginx serves the React app and proxies same-origin `/api/` to the gateway, so the browser needs no CORS |
| Service registry + client-side load balancing | Eureka and Spring Cloud LoadBalancer (`lb://` routes, Feign) |
| Externalised config with hot reload | `config-server` serves `backend/config-repo/`; services poll every 5 s |
| Database per service | One PostgreSQL instance, one database and one role per business service |
| Event-driven choreography | Processes run as event chains on `learning.events`, no central orchestrator |
| Transactional outbox | payment, enrollment and certificate services write the event in the same transaction as the state change |
| Idempotent consumer and DLQ | Each consumer de-duplicates on `eventId`, retries 3 times, then dead-letters |
| Idempotency key | `POST /checkouts` carries a client key, so a repeat never charges twice |
| Optimistic concurrency | `ETag` / `If-Match` on course and lesson edits; a stale write gets 409 |
| Circuit breaker and fallback | Resilience4j on every Feign client |

## Components

```mermaid
flowchart TB
  subgraph Edge
    FE[frontend nginx :9100]
    GW[api-gateway :9080]
  end
  subgraph Platform
    EU[discovery-server Eureka :9761]
    CS[config-server :9888]
  end
  subgraph Business
    AU[auth :9001]
    CO[course :9002]
    EN[enrollment :9003]
    PA[payment :9004]
    CE[certificate :9005]
    RE[review :9006]
    NO[notification :9007]
  end
  subgraph Infra
    PG[(PostgreSQL :9432)]
    MQ((RabbitMQ :9672))
    MP[Mailpit :9825]
  end
  FE --> GW --> AU & CO & EN & PA & CE & RE
  AU & CO & EN & PA & CE & RE & NO --> PG
  PA & EN & CE & NO --> MQ
  NO --> MP
  GW -.registers.-> EU
  CS -.config.-> GW
```

## Port map

All host ports are in the 9xxx range (set by the constitution; `scripts/up.sh` checks every one).

| Component | Host port |
|---|---|
| frontend (nginx) | 9100 |
| api-gateway | 9080 |
| discovery-server (Eureka) | 9761 |
| config-server | 9888 |
| auth-service | 9001 |
| course-service | 9002 |
| enrollment-service | 9003 |
| payment-service | 9004 |
| certificate-service | 9005 |
| review-service | 9006 |
| notification-service | 9007 |
| echo-service | 9099 |
| PostgreSQL | 9432 |
| RabbitMQ AMQP / management | 9672 / 9673 |
| Mailpit SMTP / web UI | 9025 / 9825 |
| Prometheus | 9090 |
| Grafana | 9030 (container port 3000) |

## Key flows

### 1. Every protected request
The browser calls `/api/...` on nginx, which proxies to the gateway. The gateway generates a correlation
ID, applies CORS and the rate limit, verifies the JWT, **removes the token** and forwards `X-User-Id` and
`X-User-Role` to the service. Services never validate tokens themselves.

### 2. Paid checkout to enrollment (asynchronous, exactly-once in effect)
```mermaid
sequenceDiagram
  participant U as Student
  participant P as payment-service
  participant Q as RabbitMQ
  participant E as enrollment-service
  participant N as notification-service
  U->>P: POST /checkouts (idempotency key)
  P->>P: save payment + outbox row (one transaction)
  P-->>U: SUCCEEDED
  P->>Q: payment.succeeded (outbox relay)
  Q->>E: payment.succeeded
  E->>E: create enrollment (idempotent on eventId)
  E->>Q: enrollment.created
  Q->>N: enrollment.created
  N->>N: send email (once)
  U->>E: poll /enrollments/{id}/progress until 200
```
The web app polls once a second for up to 15 s and then says enrollment is "still being confirmed".

### 3. Completing a course to a certificate
Marking the last lesson complete flips the enrollment to completed **exactly once**, even under ten
concurrent completions. `enrollment-service` publishes `course.completed`; `certificate-service` issues one
certificate per student per course (a 16-character verification code) and publishes `certificate.issued`;
`notification-service` emails it.

### 4. Content gating (synchronous, fail-closed)
`course-service` asks `enrollment-service` "is this user enrolled?" over Feign before returning lesson
content. If that lookup fails, content is **not** released.

### 5. Reviews
`review-service` asks `enrollment-service` the same question before accepting a review. If the lookup is
unavailable the write is rejected (503), never silently allowed. See [Reviews Feature](Reviews-Feature).

## Event catalogue

| Routing key | Producer | Consumer | Effect |
|---|---|---|---|
| `payment.succeeded` | payment-service | enrollment-service | Create enrollment |
| `enrollment.created` | enrollment-service | notification-service | "You're enrolled" email |
| `course.completed` | enrollment-service | certificate-service | Issue one certificate |
| `certificate.issued` | certificate-service | notification-service | "Your certificate" email |

Envelope for every event: `eventId`, `type`, `version`, `occurredAt`, `correlationId`, `payload`.
`review-service` neither publishes nor consumes events.

## Security model

- **Access token:** JWT, HS256, 15-minute lifetime. **Refresh token:** 30 days, **rotated on every use**; reusing a spent one revokes the whole session (treated as theft).
- **Coarse checks at the gateway** (authenticated, administrator role), **ownership checks inside each service** (your own payments, enrollments, reviews).
- **Internal endpoints** such as `GET /api/v1/internal/enrollments/{courseId}/{userId}` have no gateway route, so clients cannot reach them.
- **Secrets** live in `.env` (git-ignored); `.env.example` documents each variable with a placeholder. Passwords use BCrypt.
- **Frontend:** access token in memory only, refresh token in `sessionStorage`, never `localStorage` or cookies; server text is rendered as text only; strict security headers from nginx.
- **Errors:** every client-visible error is RFC 7807 problem details with a `correlationId`, shown to users as a reference code.

## Data

One PostgreSQL instance hosts a database per service, created by a one-shot `db-init` container, each with
its own credentials. Schemas are managed by Flyway. Consistency is strong inside a service and **eventual**
between services (an enrollment normally appears within about 10 s of a payment).

## Shared libraries (and their limit)

Only two exist, and domain logic is forbidden in both: `shared-events` (the event envelope) and
`platform-common` (problem-details errors, correlation ID, structured JSON logging, registry/config wiring).
A test (`NoWiringCodeTest`) fails if a service writes its own wiring.
