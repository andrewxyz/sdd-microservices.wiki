# Harness Engineering

**Harness engineering** is designing everything around an AI coding agent so it works reliably over many sessions: persistent context, rules, tools, verification and evals. The agent is the engine; the harness is the rest of the car. LearnHub adopted the templates from the [Learn Harness Engineering course](https://walkinglabs.github.io/learn-harness-engineering/en/resources/templates/).

## Why this project fits

LearnHub already had much of a harness before the templates: a constitution, spec-kit skills (specify, plan, tasks, implement, analyze), project skills (`learnhub-ui-test`, `playwright-cli`, `security-audit`), a graphify graph with a rebuild hook, test-first suites and CI. What was missing was a repo-local place for session state and rules: no `CLAUDE.md`, no progress log, no feature tracker, no start-up check. Those rules lived only in personal memory.

## What was added

| File | Purpose |
|---|---|
| `CLAUDE.md` | The agent's first read: start loop, one active feature, evidence before "done", never merge without approval, no co-author trailer, Docker via WSL, do not read `.env` |
| `init.sh` | Start-up check: frontend typecheck + Vitest (89 tests passed when first run); `VERIFY_BACKEND=1` adds backend tests in WSL |
| `feature_list.json` | Tracker with statuses `not_started`, `in_progress`, `blocked`, `passing`, plus verification steps and evidence; one feature active at a time |
| `claude-progress.md` | Session log: goal, verification run, evidence, risks, next best step |
| `session-handoff.md` | Compact note for the next session |
| `docs/harness/clean-state-checklist.md` | Walk before ending a session |
| `docs/harness/evaluator-rubric.md` | Score finished work 0-2 on six categories; verdict Accept, Revise or Block |
| `docs/harness/quality-document.md` | Grades (A-D) per domain and layer, to compare after harness changes |

## How a session runs

1. Read the progress log, handoff note and feature list; check `git log`.
2. Run `./init.sh` to confirm the baseline is not already broken.
3. Pick one feature; new features go through spec-kit.
4. Verify with the steps in `feature_list.json`, record evidence, then mark `passing`.
5. Update the log, walk the checklist, leave a clean restart path.

## How it fits with spec-kit

Spec-kit defines **what** to build and keeps the design honest (spec, plan, tasks). The harness keeps **sessions** honest (state, evidence, handoff). `feature_list.json` points at the spec folders; it does not replace them.

## Honest caveats

- Specs 001-008 are marked `passing` from their merge history, not a fresh full run; backend tests have not been re-run under the new harness.
- The quality-document grades are estimates from existing docs and the two [security audits](Security-Audits), not measurements.
- There are no hooks or evals yet. Enforcement is by instruction in `CLAUDE.md`, which an agent can ignore. Candidate next steps: a pre-commit hook running `init.sh`, a shared permission allowlist, and an eval set for the UI-test skill.
- The `sec-001` to `sec-005` entries track the unvalidated security leads and hardening notes.

See also: [Spec-Driven Development](Spec-Driven-Development), [Tooling Experiments](Tooling-Experiments), [Testing](Testing).
