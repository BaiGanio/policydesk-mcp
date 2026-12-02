# ADR-0052: Test budget — 3 to 5 tests per task, the rest in a carry-forward issue

- **Status:** Proposed
- **Date:** 2026-12-02
- **Amends:** [ADR-0044](0044-definition-of-done.md) (behaviour item), [ADR-0045](0045-test-first-where-it-pays-off.md) (scope of test-first), [MCP tool design guideline](../../guidelines/mcp-tool-design.md) (tests section)
- **Related:** [ADR-0048](0048-github-issues-milestones-board.md), question I3

## Context

This is a demo project. The goal is a working demo early (owner priority: time to demo). Earlier rules asked for many tests per endpoint and tool. That risks spending more time on tests than on working code.

## Options

### Option 1 — A fixed test budget per task, the rest carried forward
- Good: code moves fast; the most important behaviour is still proven; nothing is forgotten.
- Bad: less coverage until the carry-forward items are done.

### Option 2 — Full test sets per task (as before)
- Good: maximum safety.
- Bad: slow; tests crowd out features.

## Decision

The owner chose **Option 1** (2026-12-02).

Rules:
1. **3 to 5 tests per task.** Pick the most obvious ones: usually the happy path, the most likely failure, and the main security rule (for example "no permission → 403").
2. **Everything else goes to a carry-forward issue.** One carry-forward issue per milestone, label `carry-forward`. It lists the tests and small tasks we skipped, each with a link to the PR where it came up.
3. Test-first (ADR-0045) still applies, but only to those 3–5 tests.
4. **Not counted in the budget** (they are automatic checks, not hand-written per task): the contract drift check, `oasdiff`, the MCP list snapshots, the permission matrix test, architecture tests, and the secret scan. They are written once and cover every task.
5. The definition of done (ADR-0044) "Behaviour" item now means: 3–5 tests that prove the main behaviour, and a carry-forward entry for the rest.
6. At the end of each phase, the owner picks which carry-forward items to do now, move to the next milestone, or drop.

## Consequences

- Good: faster to each demo; skipped work is visible, not lost.
- Bad / trade-offs we accept: lower coverage between phases.
- Follow-up work: add the `carry-forward` label and a "Carry-forward" issue template (Phase 1 GitHub setup, ADR-0048).
