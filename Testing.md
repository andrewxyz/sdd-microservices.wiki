# Testing

Testing is a constitutional rule here (principle VI, non-negotiable): tests are written first, seen to
fail, then the code makes them pass. A feature is not done until its acceptance scenarios pass.

## Layers

| Layer | Tool | Where | Run with |
|---|---|---|---|
| Backend unit tests (`*Test`) | JUnit 5 | each service | `mvn test` (no Docker needed) |
| Backend integration tests (`*IT`) | JUnit 5 + **Testcontainers** (PostgreSQL, RabbitMQ) + WireMock for HTTP upstreams | each service | `mvn -f backend/pom.xml verify` (needs Docker) |
| Feign contract tests | WireMock | per Feign client | part of the above |
| Event serialization tests | JUnit | `shared-events` and consumers | part of the above |
| Infrastructure tests | JUnit | `backend/infra-tests` | part of the above |
| Frontend tests | **Vitest + Testing Library** | `frontend/src/**/*.test.ts(x)` | `cd frontend && npm test` (89 tests) |
| Platform smoke tests | shell | `scripts/smoke-test.sh` | see below |
| Manual browser guide | humans | `LearnHub-Manual-Testing-Guide.docx` | follow the guide |
| Browser automation | `playwright-cli` | skill `learnhub-ui-test` | see [Tooling Experiments](Tooling-Experiments) |

Rules that shape the tests: **H2 is not allowed** for persistence tests (real PostgreSQL via Testcontainers);
every Feign client has a contract test; every event has a serialization test; Vitest is used for logic (API
client, session, checkout) rather than snapshots.

## Notable infrastructure tests

`backend/infra-tests` checks the repository itself, not business logic:

- `ComposeFileTest`: the compose file matches the rules: ports follow the constitution and only the owning service uses a reserved port, every long-running service has a health check, data uses named volumes, startup order is right, and the config repo is mounted read-only.
- `NoWiringCodeTest`: no service writes its own registry, config or logging wiring; that belongs to `platform-common`.
- `NoHardcodedAddressTest`: no hard-coded hosts or ports.
- `EnvExampleTest`: every variable the compose file needs is documented in `.env.example`.

## Platform smoke tests

```bash
scripts/smoke-test.sh              # health, databases, broker, mail, gateway, registry
scripts/smoke-test.sh --scale      # two echo copies, load spread, a crashed copy
scripts/smoke-test.sh --lifecycle  # data survives a restart; down -v wipes it
```

The script has its own tests under `scripts/tests` (with a fake `docker`), runs `shellcheck` clean, and all
modes are gated in CI.

## The manual testing guide

`LearnHub-Manual-Testing-Guide.docx` is written for a **non-technical tester**: 47 tests in seven groups
(A to G): looking around without an account, creating an account and signing in, joining a course, studying
and tracking progress, certificates, the account page, and things that should work everywhere. Each test
says what it checks, what to do, what you should see, and what to write down if it fails (including the
error's reference code). It targets the student web app only.

## Browser automation with Playwright

`playwright-cli` drives a real browser against the running stack. A walkthrough on 26 October covered login
(empty, wrong, correct), registration, session-storage rules, catalog ratings, and the full review flow. It
found five real problems, all fixed with unit tests. It is a **manual, agent-driven check**, not part of the
automated suite: the constitution names only Vitest and Testing Library as frontend test tools, so a
permanent Playwright suite would need an amendment. Full guide:
[docs/playwright-ui-testing.md](https://github.com/andrewxyz/sdd-microservices/blob/master/docs/playwright-ui-testing.md).

## Where testing was limited

- Backend integration tests need Docker. During development WSL became corrupted after a parallel image build, so integration tests for some changes were run later, one module at a time.
- The review UI work was verified with unit tests, a build, and a browser walkthrough; the batch endpoint's integration test (`ReviewSummariesIT`) was run separately and passed.
- There is no load or security testing yet (see [Known Issues and Roadmap](Known-Issues-and-Roadmap)).
