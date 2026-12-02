# ADR-0051: One root CLAUDE.md for the implementation phases

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question J3, [ADR-0044](0044-definition-of-done.md), [ADR-0045](0045-test-first-where-it-pays-off.md), [ADR-0046](0046-trunk-based-short-branches.md), [ADR-0047](0047-conventional-commits.md), [ADR-0016](0016-apim-consumption-zero-cost.md)

## Context

`CLAUDE.md` holds the rules for the AI agent. Today it is written for Phase 0 (brainstorm, no code). When the plan is accepted, it must change for coding.

## Options

### Option 1 — One root `CLAUDE.md` that links to ADRs and guidelines
- Good: one place; easy to review.
- Bad: no folder-specific rules.

### Option 2 — Root file + small `CLAUDE.md` files per area
- Good: rules load only where they matter.
- Bad: more files to keep in sync; not needed at our size.

## Decision

We choose **one root `CLAUDE.md`**, under about 150 lines, that links to ADRs and `docs/guidelines/` for details. It is rewritten at **Step 7** of session 01, when the owner accepts `docs/plan.md`.

**Content of the Phase 1 `CLAUDE.md`:**

1. **What the repo is** and the current phase.
2. **Commands:** `dotnet build`, `dotnet test`, `aspire run`, `azd up`, `azd down --purge`, demo scripts.
3. **Workflow per change:** issue → branch (ADR-0048) → failing-tests diff for test-first items (ADR-0045) → code → definition-of-done checklist (ADR-0044).
4. **Owner's standing requests** (always):
   - A ready **commit message** (Conventional Commits, ADR-0047) after **every** file or code change.
   - **Diagrams wherever they help** (Mermaid): flows, components, sequences, states. Update the README "Architecture at a glance" when a component or connection changes.
   - An **ADR** for every decision; an **interview note** for every new ADR.
   - Simple English (ASD-STE100 style): short sentences, active voice, one idea per sentence.
   - Trade-offs: at most 2 options, with a recommendation. State the time cost to the demo.
5. **Never without the owner's OK:** commit, push, merge, tag, create GitHub issues/labels/releases, deploy, or make the repo settings change.
6. **Do not touch without asking:** the decision text of an accepted ADR (write a new ADR instead); committed contract files without a reason in the PR; paid SKUs in `infra/`; role and group names in the realm file and Entra definitions.
7. **Always keep:** the neutrality rule (fake names and data only), the €0 rule (ADR-0016), no secrets ever, never weaken a test.
8. **Check fast-changing facts** (versions, prices, specs, licenses) against current docs before recommending them; say when unsure.

The Phase 0 brainstorm instructions move to `docs/sessions/01-architecture-brainstorm.md` (they are already there).

## Consequences

- Good: one short, reviewable rulebook; details stay in ADRs and guidelines.
- Bad / trade-offs we accept: no folder-specific rules. Revisit if `CLAUDE.md` grows past ~150 lines.
- Follow-up work: rewrite `CLAUDE.md` at Step 7.
