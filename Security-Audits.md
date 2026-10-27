# Security Audits

LearnHub was audited twice with the Cloudflare [security-audit skill](https://github.com/cloudflare/security-audit-skill), stored in the repo at `.claude/skills/security-audit/`. The full reports are committed under [`docs/security-audit/`](https://github.com/andrewxyz/sdd-microservices/tree/master/docs/security-audit).

## How the skill works

A six-phase workflow run by a parent agent and fresh sub-agents:

1. **Reconnaissance**: map the stack, trust boundaries and entry points.
2. **Coverage-led hunting**: a coverage ledger of units (surface x boundary x attack class); hunters each take some units and return structured candidates.
3. **Candidate validation**: a fresh verifier tries to refute every candidate.
4. **Structured output**: `findings.json`, checked by a validator.
5. **Independent record verification**: another fresh agent re-checks each final record.
6. **Reports**: `REPORT.md`, `NEEDS-VALIDATION.md`, `FINDINGS-DETAIL.md`.

Critic agents check that coverage is complete after each hunting wave. Verdicts are `confirmed` (reproduced locally), `needs_validation` (a specific lead that source alone cannot settle) or `rejected`. Only confirmed findings get a severity.

## Why everything is "needs validation"

The skill only executes target code inside an OS-enforced sandbox. This Windows host has none, so both runs were **source-only**: agents read code but ran nothing. That is why run-1 has zero confirmed findings even though it has real leads. The skill's validators also could not run natively, so they ran in a no-network `node:24-alpine` container.

## Results

| Run | Scope | Confirmed | Needs validation | Rejected | Agent calls |
|---|---|---|---|---|---|
| run-1 | api-gateway, auth-service (standard) | 0 | 9 | 1 | 34 of 40 |
| run-2 | frontend (standard) | 0 | 0 | 1 | 8 of 28 |

### run-1: backend leads (ordered by consequence)

1. **Admin route bypass**: the ADMINISTRATOR-only role-change route exists only as gateway metadata; a path like `/api/v1/auth//accounts/...` might miss the predicate. If so, a student could grant themselves admin.
2. **Published ports**: Docker publishes auth-service and other service ports on the host; a caller reaching port 9001 directly could forge `X-User-Id`.
3. **Refresh-token race**: rotation is not atomic, so two simultaneous uses of one token may both succeed.
4. **Login lockout**: the throttle is keyed on the gateway's address, so five bad logins could lock everyone out.
5. **Actuator `refresh`** looks unauthenticated under the default `local` profile.
6. **Shared rate-limit bucket**: all browser users behind nginx share one bucket.
7. **Last-administrator race**: two admins demoting each other at once could leave none.
8. **Account enumeration** via register 409 (deliberate requirement) and login timing.
9. **Throttle map growth**: the login failure map never evicts, though slowly.

Rejected: placeholder secrets in `.env.example` (nothing hardcodes them); kept as a hardening note to reject `change-me*` at startup.

### run-2: frontend

No exploitable finding. The single lead, an open redirect through the login `returnTo` parameter, was **rejected**: the installed react-router 8.4.0 throws "External navigation is not allowed" for absolute, `//` and `javascript:` targets (checked in `node_modules/react-router`).

Good practice confirmed: access token in memory only, refresh token in per-tab `sessionStorage`, no cookies (so no CSRF), no raw-HTML sinks (server text is always React text), single-flight refresh, sound checkout idempotency, and nginx sends CSP, `X-Frame-Options: DENY`, `nosniff` and `Referrer-Policy`.

Hardening notes: encode path ids with `encodeURIComponent`; add `frame-ancestors`, `base-uri` and `form-action` to the CSP; guard the refresh-after-logout race; pin the `node` and `nginx` image tags; add a `/`-prefix check on `returnTo`; HSTS and TLS before any real deployment.

## Limits to remember

- **Partial coverage.** Both runs were budget-capped. run-1 deferred three units and skipped the final clean critic; run-2's final critic found one gap, which an extra hunter covered without a further critic. Neither can claim nothing was missed.
- **Leads are not vulnerabilities.** The run-1 leads still need a throwaway local stack to reproduce.
- **Process slips**, disclosed in the reports: run-2's recon was done by the parent instead of four agents, and both run-2 critics were given a stale scope text.
- Run-1 had one agent grep the git-ignored `.env` with its output redacted; no value was printed or stored.

## Suggested next steps

Reproduce leads 1 and 2 on a throwaway stack, then fix them test-first; add `@Valid` to the auth-service request bodies; reject `change-me*` secrets at startup; unpublish internal ports.

See also: [Known Issues and Roadmap](Known-Issues-and-Roadmap), [Tooling Experiments](Tooling-Experiments), [Testing](Testing).
