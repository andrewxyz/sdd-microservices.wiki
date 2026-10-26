# Lessons Learned

What went wrong, what was found late, and what would be done differently. Written plainly because these
are the useful parts.

## Process

- **Verify against the running system, not just the tests.** The platform foundation passed its tests and
  still had a rate-limit refresh listening for the wrong event, a route check that failed open, and a
  correlation ID that vanished across a thread hop. Measuring the live stack found all three.
- **A claim is not a result.** Early in the work an update was reported as done when a container had not been
  recreated; only checking the container's age exposed it. Since then, "done" means seen working.
- **The `clarify` step was skipped for specs 007 and 008.** The constitution says every spec goes through
  specify, clarify, plan, tasks and implement. The shortcut worked here, but it is a deviation.
- **Specs can state things the code does not do.** Spec 008 assumed reviews are listed newest first; the
  implementation set no sort order, so paging was not stable. Writing this wiki surfaced it, a failing test
  proved it, and it is now fixed (see [Known Issues and Roadmap](Known-Issues-and-Roadmap)).
- **Copying a template blindly adds machinery.** The certificate-service pattern includes an outbox and a
  RabbitMQ listener. review-service needs neither, and the plan said so explicitly instead of copying.

## Tooling

- **Unscoped AI tooling can burn a budget silently.** One unscoped graphify update started indexing ~94
  documents through subagents (about 150k tokens spent before it was stopped). Scope every update, and
  watch delegated agents.
- **Measure before believing.** graphify looked helpful in a demo and showed no saving in a controlled A/B
  run. Its overhead (graph build, wasted indexing) was larger than any per-task gain.
- **Be honest about what was and was not tested.** The Obsidian arm of the experiment was optional for the
  agent and unused, so Obsidian was never tested; the write-up says so rather than claiming a verdict.

## Environment

- **WSL2 can corrupt under memory pressure.** Building every Docker image in parallel on a ~7.5 GB WSL VM
  crashed BuildKit (`SIGBUS`), then corrupted the Ubuntu distro's filesystem until Windows was restarted.
  Build images one at a time on small machines, or build once in CI and pull.
- **`up.sh` once printed "Platform is up" with no containers running**, because an empty `docker compose ps`
  counts as "nothing unhealthy". Scripts that report success need a positive check, not an absence of failure.
- **Token limits end sessions mid-task.** One commit message records "Unfinished frontend task due to token
  limit usage". Work was resumed from a written summary, so keep the plan and task list current in files.

## Frontend and delivery

- **A stale cached bundle makes a fixed bug look unfixed.** nginx sent no cache header for `index.html`, so
  a browser kept running the old build after a deploy. It now sends `Cache-Control: no-cache`.
- **A same-origin proxy can still look cross-origin.** nginx forwarded `Host` without the port, so the gateway
  treated a same-origin call as cross-origin and returned 403. A quick fix added the origin to the CORS list,
  which contradicts the constitution; the root fix is recorded as a to-do.
- **Cold starts look like bugs.** The first requests after the stack starts can return 503 or 504 while
  services register. Retry once before reporting.
- **Error pages must tell the truth.** A timeout was shown as "this course is no longer available". Only a
  real 404 should say that.
- **UI state needs initial truth.** The enroll panel only learned about enrollment from this visit's click,
  so returning students were offered a second enrollment.

## What worked well

- Constitution plus a per-plan **Constitution Check**: arguments about design were settled by a written rule.
- Transactional outbox, idempotent consumers and idempotency keys: the payment-to-enrollment chain is
  exactly-once in effect, and tested under concurrency.
- OpenAPI-generated frontend types and RFC 7807 errors with correlation IDs end to end.
- A simulated payment provider: the full checkout can be tested without real money.
- Browser automation with a visible window: defects that no unit test could see appeared in minutes.
