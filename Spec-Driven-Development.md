# Spec-Driven Development

LearnHub was built with **[GitHub Spec Kit](https://github.com/github/spec-kit)** driven by Claude Code
skills. The idea: the specification, not the code, is the source of truth. Rules are written once, each
feature is specified before it is planned, planned before it is broken into tasks, and implemented test-first.

## The workflow

```mermaid
flowchart LR
  C[Constitution] --> S[specify] --> CL[clarify] --> P[plan] --> T[tasks] --> A[analyze] --> I[implement]
```

| Step | Skill | Output |
|---|---|---|
| Constitution | `speckit-constitution` | `.specify/memory/constitution.md`: the rules every spec must obey |
| Specify | `speckit-specify` | `specs/<nnn>-<name>/spec.md` (user stories, requirements, success criteria) and a quality checklist |
| Clarify | `speckit-clarify` | Up to five targeted questions answered back into the spec |
| Plan | `speckit-plan` | `plan.md` with a **Constitution Check**, plus `research.md`, `data-model.md`, `contracts/`, `quickstart.md` |
| Tasks | `speckit-tasks` | `tasks.md`: dependency-ordered tasks grouped by user story, tests before code |
| Analyze | `speckit-analyze` | A read-only consistency check across spec, plan and tasks |
| Implement | `speckit-implement` | The code, task by task, ticking each task off |

Each spec lives on its own branch and is merged when its acceptance scenarios pass.

## The constitution (the rules)

Thirteen principles, enforced by review and, in several cases, by tests.

| # | Principle | In one line |
|---|---|---|
| I | Monorepo layout and independent deployability | `backend/` and `frontend/` build and deploy independently |
| II | Service ownership and data isolation | One bounded context and one database per service; no cross-service reads or joins |
| III | Discovery and configuration | Everything registers with Eureka and loads config from the config server (fail-fast) |
| IV | Gateway as the only entry point | Protected by default; public routes listed explicitly |
| V | Sync and async communication | Feign with circuit breakers; events on one topic exchange with an envelope, idempotent consumers, DLQs |
| VI | **Test-first quality (non-negotiable)** | Tests written and seen to fail first; Testcontainers, never H2 |
| VII | Security and secrets | BCrypt, short-lived JWTs, no committed secrets |
| VIII | Errors and observability | RFC 7807 with a `correlationId`; health probes; structured logs; a Prometheus scrape endpoint on every service, with dashboards and alerts as committed config (v1.4.0) |
| IX | Conventions | `/api/v1` paths, Flyway migrations, versions only in the parent POM, the 9xxx port map |
| X | Simplicity | The simplest design that meets the spec; no new technology without an amendment |
| XI | Frontend stack | React 19, strict TypeScript, Vite, React Router; no UI framework, no state library |
| XII | Frontend session and security | Tokens in memory and `sessionStorage` only; text rendered as text; single-flight refresh |
| XIII | Frontend-backend boundary | Same-origin `/api/`; no absolute URLs; types generated from contracts |

Every plan must include a **Constitution Check**, and any deviation must be written down with a
justification. The constitution was ratified at v1.0.0 on 17 October and amended as the project grew
(v1.1.0 added root files, health probes and WireMock; v1.2.0 added the frontend principles; a later patch
recorded review-service as built; v1.4.0 approved Prometheus, Grafana and the Micrometer registry for observability, see [Monitoring](Monitoring)).

## The specs

| Spec | Folder | Subject |
|---|---|---|
| 001 | `specs/001-platform-foundation` | Registry, config server, gateway, echo service, startup script, smoke tests |
| 002 | `specs/002-user-auth` | Accounts, JWT login, refresh rotation, roles |
| 003 | `specs/003-course-catalog` | Catalog, authoring, publish lifecycle |
| 004 | `specs/004-checkout-enrollment` | Checkout, simulated payments, reliable enrollment |
| 005 | `specs/005-progress-certificates-notifications` | Progress, completion, certificates, emails |
| 006 | `specs/006-student-web-app` | The React student app |
| 007 | `specs/007-review-service` | Ratings and reviews backend |
| 008 | `specs/008-review-ui` | Ratings and reviews in the web app |

Each folder holds `spec.md`, `plan.md`, `research.md`, `data-model.md`, `quickstart.md`, `contracts/` and
`tasks.md`. The contracts are the OpenAPI files the frontend generates its types from.

## What the method bought, and what it cost

**Bought:** requirements that are testable before code exists; decisions with written reasons (for example
"why review-service has no messaging"); a constitution check that caught a design shortcut; contracts that
turned drift into compile errors; a task list that a subagent could execute without extra context.

**Cost:** a lot of documents for a small system, and discipline to keep them true. The `clarify` step was
skipped for specs 007 and 008 to save time, which the constitution technically requires; see
[Lessons Learned](Lessons-Learned).
