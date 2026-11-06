# Known Issues and Roadmap

LearnHub runs well as a **local, single-host demo**. It is not production-ready. This page lists what is
known to be unfinished and the planned path. Details and trade-offs are in
[ARCHITECTURE.md](https://github.com/andrewxyz/sdd-microservices/blob/master/ARCHITECTURE.md) section 4 and 5.

## Known issues

| # | Issue | Status |
|---|---|---|
| 1 | ~~Review list had no explicit sort order~~ (paging could repeat or skip rows; spec 008 assumed newest first). | **Fixed** (commit `ea2fd6c`): sorted by `createdAt` descending with `id` as a tie-break, with an integration test that pages through reviews saved oldest first |
| 2 | **CORS workaround deviates from constitution XIII.** `http://localhost:9100` was added to the gateway's allowed origins because nginx forwards `Host` without the port. The calls are same-origin, so no origin should be needed. | Open: forward `Host: $http_host` (or forwarded headers), remove the origin, add a smoke test |
| 3 | **Tailwind CSS deviates from constitution XI** ("plain CSS, no UI framework"). Adopted at the owner's request. | Open: amend the constitution or revert |
| 4 | **`up.sh` can report "Platform is up" with zero containers.** | Open: fail on zero running or any missing service |
| 5 | **Outbox relays are not scale-out safe.** Two replicas of payment, enrollment or certificate service would both publish the same rows (no row lock). Consumers de-duplicate on `eventId`, so correctness holds; only traffic is wasted. | Open: claim rows with `FOR UPDATE SKIP LOCKED` |
| 6 | README still says no CORS configuration is needed, which contradicts item 2 | Open: update after item 2 |
| 7 | IPv6 clients cannot reach nginx (it listens on IPv4 only) | Open: add `listen [::]:80;` |
| 8 | The manual testing guide expects four sample courses; the seeded database has two | Open: align the guide or the seed |
| 9 | `clarify` was skipped for specs 007 and 008 | Recorded in [Lessons Learned](Lessons-Learned) |

## Limits of the design today

- **Spring Boot 3.5 and Spring Cloud 2025.0** are the final open-source releases of their lines (an accepted risk in the constitution). A move to Spring Boot 4 / Spring Cloud 2025.1 should happen before production.
- **JWTs are signed with HS256** and one secret shared by auth-service and the gateway. Asymmetric signing with a JWKS endpoint would stop a leaked gateway from minting tokens.
- **Rate limiting is in memory per gateway instance**, so N replicas allow N times the intended limit.
- **No cache, no tracing, no log aggregation.** Metrics are covered by Prometheus and Grafana (see [Monitoring](Monitoring)), but traces and searchable logs are not: logs are read with `docker compose logs`. Alerts show in Grafana only and are not sent to email or chat.
- **Single nodes** for PostgreSQL, RabbitMQ and Eureka; no backups or high availability.
- **Config server reads the working tree**, not a Git-backed repository.
- **Payments and email are simulated** (test tokens and Mailpit).
- **Reviews:** no moderation beyond a small blocked-word list, no replies, no helpfulness votes, no sorting or filtering the catalog by rating.
- **No instructor or administrator web app**: those roles work through the API only.

## Roadmap (from the architecture document)

| Phase | Theme | Highlights |
|---|---|---|
| 0 | Harden what exists (1 to 2 weeks) | Fix the open issues above; a runbook (DLQ depth alerting is done, see [Monitoring](Monitoring)) |
| 1 | Production foundations (3 to 5 weeks; needs constitution amendments) | Asymmetric JWT signing, Spring Boot 4 upgrade, Redis-backed rate limiting, Git-backed config and a secrets manager, observability: tracing (OpenTelemetry) and log aggregation (Prometheus and Grafana are done, see [Monitoring](Monitoring)) |
| 2 | First production deployment (3 to 4 weeks) | Managed PostgreSQL with HA, quorum-queue RabbitMQ, TLS, WAF, images built in CI |
| 3 | Real-world integrations (2 to 4 weeks) | A real payment provider with signed, idempotent webhooks and reconciliation; a transactional email provider (Mailpit stays for local and CI) |
| 4 | Scale the hot paths (driven by metrics) | HTTP caching and a CDN for the catalog, a read replica, consumer scaling on queue depth, local read models fed by catalog events instead of Feign lookups |
| 5 | Product expansion | Instructor and administrator web apps as separate specs and frontends; optional search service; a review-change event only if something needs to consume it |

Options considered and **rejected** in the architecture document: collapsing into a modular monolith,
serverless consumers, Kafka instead of RabbitMQ, and a central saga orchestrator.
