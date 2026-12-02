# ADR-0044: Definition of done as a full checklist in every PR

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0052](0052-test-budget-and-carry-forward.md) (3–5 tests per task, the rest in a carry-forward issue)
- **Related:** open question I4, questions I3, J1; ADRs 0014, 0015, 0016, 0025, 0027, 0028, 0042, 0043

## Context

Many earlier decisions only work if every change follows them: contracts, permissions, idempotency, no personal data in logs, the €0 rule, the README diagram. Without a checklist, these rules get forgotten in small PRs.

The owner reviews every diff. A checklist makes that review faster and more complete.

## Options

### Option 1 — Full checklist in the PR template
- Good: every rule from the ADRs is checked on every PR. Items that do not apply are marked "n/a".
- Bad: a longer PR description.

### Option 2 — Short list (tests, contracts, review)
- Good: faster.
- Bad: misses security, observability, docs and cost checks.

## Decision

We choose **the full checklist**, kept in [docs/guidelines/definition-of-done.md](../../guidelines/definition-of-done.md). The PR template (J1) copies it.

Rules:
1. Every PR ticks each item or writes "n/a" with a short reason. Items are never deleted.
2. The owner does not merge a PR with an unticked item that applies.
3. When a new ADR adds a rule that every change must follow, the checklist is updated in the same PR.

## Consequences

- Good: rules from 40+ ADRs stay alive in daily work. Faster, more complete reviews.
- Bad / trade-offs we accept: longer PR descriptions.
- Follow-up work: J1 (PR template), I3 (which tests run where).
