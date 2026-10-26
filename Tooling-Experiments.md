# Tooling Experiments: graphify, Obsidian and Playwright

Beyond the product itself, the project was used to try three AI-assisted developer tools and to measure
whether they pay off. The results are mixed, and recorded honestly.

## graphify: a knowledge graph of the code

[graphify](https://github.com/Graphify-Labs/graphify) parses a folder into a queryable graph (classes,
methods, imports, calls) with community detection. Code is parsed locally with tree-sitter and costs **no
LLM tokens**; only documents and configuration use model calls.

- Built over `backend/` and `frontend/` (about 2,500 to 2,700 nodes and 8,400 to 8,900 edges, around 110 to 117 communities as the code grew).
- Commands: `graphify query "<question>"`, `graphify explain "<symbol>"`, `graphify path "A" "B"`, `graphify . --update`.
- **Git hooks** (`graphify hook install`) rebuild the graph after each commit from the changed code files, again with no tokens. Docs are ignored by the hook.
- The output (`graphify-out/`) is a local cache and is git-ignored.

### The A/B experiment

To test whether graphify saves tokens, **spec 008 was implemented twice** under identical conditions: same
model, same prompt, same task list, each in its own git worktree. Only discovery differed.

| | Arm A (control: Grep, Glob, Read) | Arm B (graphify queries, Obsidian optional) |
|---|---|---|
| Tokens | 111,380 | 117,438 (**+5.4%**) |
| Tool calls | 86 | 80 (-7%) |
| Duration | 15.6 min | 12.3 min (-21%) |
| Frontend tests | 83 pass | 79 pass |
| Diff | 22 files, +1,555 | 21 files, +1,440 |

**Verdict: no measurable token saving.** The graph correctly listed which files mattered, but its answers
were noisy and truncated, carried no file contents, and the agent still had to read every file it edited.
The feature touched a small, well-named set of files that the spec already pointed at, so there was little
discovery to shortcut. One run per arm is anecdotal; the 5% gap is within normal variance.

**Overhead made it worse:** building the graph cost about 100k tokens, and one unscoped update dispatched
five subagents to index ~94 markdown files, burning about 150k tokens before it was stopped. The lesson:
scope `--update` to the code that changed.

The control arm's code was merged. Full write-up with all reasons:
[docs/graphify-ab-test-plan.md](https://github.com/andrewxyz/sdd-microservices/blob/master/docs/graphify-ab-test-plan.md).

### Obsidian

`graphify export obsidian` writes one markdown note per symbol plus a `graph.canvas` (about 2,900 notes) so a
human can browse the graph in [Obsidian](https://obsidian.md). **Obsidian was not actually tested** in the
experiment: the plan said the agent must read notes, but the prompt said it may, and it did not. It is a
reading aid for people; the notes hold names and links, not code. Whether reading them helps an agent is
unmeasured.

## playwright-cli: driving a real browser

`playwright-cli` controls a browser from the command line and returns text snapshots of the page, which
suits an AI agent. It was used (headed, so the owner could watch) to test the live web app against the
running stack. It found six real defects that unit tests had missed; see [Reviews Feature](Reviews-Feature).

Two project skills capture it:

| Skill | Purpose |
|---|---|
| `playwright-cli` | Command reference (open, click, fill, snapshot, requests, tracing, video, mocking) |
| `learnhub-ui-test` | The LearnHub test plan: scenarios for login, registration, storage rules, catalog ratings and the review flow, with expected results, pitfalls and a report format |

Run it from Claude Code with `/learnhub-ui-test` or just ask for a browser test. Practical traps learned:
use role and label locators (refs change per navigation); `eval` needs the function form; native dialogs are
auto-accepted, so a cancelled confirm is tested by overriding `window.confirm`; a rebuilt container may be
shown from a cached bundle until reload; the first requests after startup can be 503 or 504. Guide:
[docs/playwright-ui-testing.md](https://github.com/andrewxyz/sdd-microservices/blob/master/docs/playwright-ui-testing.md).

## Subagents and skills

Large implementation chunks (the whole of review-service, both A/B arms) were delegated to subagents
working from the task list, with the main session reviewing results. This kept the main conversation small
but needs supervision: a delegated agent once started an expensive semantic-indexing job on its own.

## Bottom line

| Tool | Worth it here? |
|---|---|
| Spec Kit + constitution | Yes: decisions have reasons, and contracts catch drift |
| Subagents for well-specified tasks | Yes, with supervision |
| Playwright for browser checks | Yes: found defects no other layer saw |
| graphify for a small task | No measurable gain; may pay off on large, cross-service, unfamiliar code |
| Obsidian for agents | Unproven; a human reading aid |
