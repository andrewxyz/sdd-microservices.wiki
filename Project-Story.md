# Project Story: from empty repository to a running platform

LearnHub was built in about ten days (17 to 26 October 2026) as an exercise in **spec-driven development**:
write the rules first, write each feature's specification and plan, break it into tasks, then implement
test-first. This page follows the git history in order.

## Timeline

| Date | What happened |
|---|---|
| **17 Oct** | Repository created from the Spec Kit scaffold. **Constitution v1.0.0** ratified, then amended to v1.1.0. **Spec 001 (platform foundation)** written, clarified, planned and analysed. The whole platform foundation is built: parent POM, `shared-events`, `platform-common`, Eureka, config server, gateway filters, echo service, a one-command startup script and smoke tests. All 153 tasks completed. |
| **18 Oct** | Verification found real bugs in the foundation, fixed the same day (see below). Spec 001 merged. Then three more specs in the same day: **002 user auth** (auth-service, JWT enforcement), **003 course catalog** (course-service), **004 checkout and enrollment** (payment-service, enrollment-service, the first events). `HOWTORUN.md` written. |
| **19 Oct** | **Spec 005**: lesson progress, certificates and email notifications (certificate-service, notification-service). Frontend work started but was cut off: the commit message reads "Unfinished frontend task due to token limit usage". |
| **20 Oct** | **Spec 006, the student web app**, built in phases (API client and generated types, sign-up and sign-in, catalog, enrollment and checkout, learn page and progress, certificates, account page, packaging). Docker run exposed a CORS problem, fixed with a workaround. `ARCHITECTURE.md` and a non-technical **manual testing guide** written. Frontend migrated to **Tailwind CSS v4** with a colourful redesign. graphify installed and a knowledge graph built. |
| **21 Oct** | **Spec 007: review-service** (the last business service, port 9006). |
| **26 Oct** | graphify documented; **spec 008** (ratings and reviews UI) implemented twice in an A/B experiment to measure graphify's token savings; UI polish fixes found by browser testing with **playwright-cli**; the browser test captured as a skill; "already enrolled" fix. |

## What each spec delivered

| Spec | Name | Delivered |
|---|---|---|
| 001 | Platform foundation | Eureka registry, config server with hot reload, API gateway (JWT hook, CORS, rate limit, correlation IDs, error handler), echo service, shared libraries, `up.sh`, `smoke-test.sh`, CI gates |
| 002 | User auth | `auth-service`: registration, login, rotating refresh tokens, roles, first administrator; gateway enforces JWTs and "protected by default" |
| 003 | Course catalog | `course-service`: categories, courses, lessons, publish/archive, search/filter/sort, optimistic concurrency with ETags |
| 004 | Checkout and enrollment | `payment-service` (idempotent checkout, simulated provider) and `enrollment-service`, linked by the `payment.succeeded` event and the transactional outbox; lesson content gated by enrollment |
| 005 | Progress, certificates, notifications | Lesson completion and progress; one-time course completion; `certificate-service` with public verification; `notification-service` emailing through Mailpit |
| 006 | Student web app | The React frontend: browse, sign up, enroll, learn, certificates, account |
| 007 | Review service | `review-service`: enrolled students rate and review courses; public listing and average rating |
| 008 | Review UI | Ratings on catalog cards, reviews section and review form on the course page, plus a batch ratings endpoint |

## Bugs the verification pass caught in the foundation (18 Oct)

Measuring the running stack against the spec found defects that tests alone had missed:

- The rate-limit configuration refresh **listened for the wrong event**, so a live config change did not apply.
- Route access control **failed open** in one case.
- The **correlation ID never reached the gateway logs** because it was lost when work moved to another thread.
- A shell script's `grep -q` under `pipefail` produced a false failure; shell scripts were not executable in a fresh clone; CRLF line endings broke a test double.

The measured success criteria were recorded in the spec: a cold start of the whole stack took **457 s**, a
warm start **104 s**, and load spread across two copies of the echo service was **50/50**.

## Decisions worth remembering

- **Database per service, no shared tables.** Enforced by the constitution, not by hope.
- **Events with a transactional outbox** for anything that changes state across services, so a payment can never succeed without its enrollment event existing.
- **The simulated payment provider** lets the full checkout flow be tested with three test-card outcomes and no real money.
- **review-service has no messaging at all.** Nothing consumes a review change, so the aggregate rating is computed on read from its own table. Copying the certificate-service pattern would have added an outbox for no reader.
- **Tailwind CSS** was adopted at the owner's request even though constitution XI says plain CSS; that deviation is recorded as needing an amendment, not hidden.
- **Frontend types are generated from the OpenAPI contracts**, so a contract change shows up as a compile error.

## The AI-assisted way of working

The whole repository was produced in sessions with Claude Code: the Spec Kit skills (`specify`, `plan`,
`tasks`, `analyze`, `implement`) drive each feature, and subagents were used for large implementation
chunks. See [Spec-Driven Development](Spec-Driven-Development) and [Tooling Experiments](Tooling-Experiments).
