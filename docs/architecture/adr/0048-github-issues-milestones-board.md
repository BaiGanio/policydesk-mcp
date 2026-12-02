# ADR-0048: GitHub Issues, milestones per phase, one project board

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question J4, [ADR-0044](0044-definition-of-done.md), [ADR-0046](0046-trunk-based-short-branches.md), [ADR-0047](0047-conventional-commits.md), question J5, `docs/plan.md` (to come)

## Context

The owner works "spec and plan first, then small steps". Every branch should have a clear "what" and "why" before code starts. Progress should be visible per phase, also for the portfolio.

## Options

### Option 1 — Issues + milestones + one small project board
- Good: free; visible progress; fits spec-first work.
- Bad: a little setup once.

### Option 2 — Issues only
- Good: less setup.
- Bad: no visible progress per phase.

## Decision

We choose **GitHub Issues, one milestone per phase, and one project board**.

Rules:
1. **Every branch starts from an issue.** Branch name: `<type>/<issue>-<short-name>`, for example `feat/12-claim-note-tool`. `<type>` uses the commit types (ADR-0047).
2. **Issue templates** (`.github/ISSUE_TEMPLATE/`, created in Phase 1):
   - **Feature:** What, Why, Acceptance criteria (testable), Out of scope, Related ADRs.
   - **Bug:** Steps, Expected, Actual, Correlation id, Environment.
   - **Spike:** Question, Time limit, Pass checks, Decides (ADR).
3. **Labels:**
   - type: `feat`, `bug`, `spike`, `docs`, `chore`
   - area: `mcp`, `api`, `worker`, `gateway`, `infra`, `identity`, `events`, `rag`
   - `cost` — anything that may touch Azure money (€0 rule)
4. **Milestones = phases** from `docs/plan.md`. Each milestone ends with a demo and a release tag (J5).
5. **Project board** with four columns: Todo, In progress, In review, Done. Built-in automation moves items when a PR opens or merges.
6. Acceptance criteria in the issue are what the tests prove (ADR-0044, ADR-0045).
7. Creating labels, templates, milestones and the board is an **outward GitHub action**: done in Phase 1, only when the owner asks.

## Consequences

- Good: a clear "what" before every branch; visible progress per phase; a strong portfolio story.
- Bad / trade-offs we accept: setup once; issue hygiene.
- Follow-up work: J5 (tags per milestone), Phase 1 setup task.
