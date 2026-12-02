# ADR-0047: Conventional Commits

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question J2, [ADR-0046](0046-trunk-based-short-branches.md), questions J4, J5, H4

## Context

We squash-merge PRs (ADR-0046), so the **PR title** becomes the commit message on `main`. We want a history that is easy to scan and can feed a changelog for releases (J5).

## Options

### Option 1 — Conventional Commits
- Good: readable history; automatic changelog; a widely used standard.
- Bad: some discipline; needs a check.

### Option 2 — Free-form messages
- Good: no rules.
- Bad: no automatic changelog; harder to scan.

## Decision

We choose **Conventional Commits**.

Format:

```
type(scope): short summary in the imperative, lower case, no period

Why the change was made (optional, short).

Closes #12
```

| Part | Values |
|---|---|
| **type** | `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore` |
| **scope** | a module or program: `claims`, `policies`, `documents`, `notifications`, `api`, `mcp`, `gateway`, `worker`, `infra`, `adr`, `demo` |

Rules:
1. **Breaking change:** `!` after the scope (`feat(api)!: ...`) and a `BREAKING CHANGE:` line in the body.
2. The body explains **why**, not what (the diff shows what).
3. `Closes #<issue>` links the issue (J4).
4. **The PR title must follow the format** (squash merge uses it). A CI check validates the PR title (H4).
5. Claude gives a ready commit message after every change in this format (`CLAUDE.md`).

## Consequences

- Good: a clean, scannable history and an automatic changelog (J5).
- Bad / trade-offs we accept: a little discipline, backed by a CI check.
- Follow-up work: H4 (PR title check), J5 (changelog from commits).
