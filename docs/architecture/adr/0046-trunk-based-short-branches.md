# ADR-0046: Trunk-based development with short branches and squash merge

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question J1, [ADR-0044](0044-definition-of-done.md), questions I3, J2, J4, J5, H4

## Context

The owner's way of working: small steps, small diffs, small PRs; the owner reviews every diff; commit or push only when the owner asks.

One person (plus an AI agent) works on the repo. `main` must always be demo-ready.

Fact: on GitHub's free plan, branch protection and rulesets work for **public** repositories; private repositories need a paid plan (GitHub Pro or higher). The repo's visibility is still open (I3).

## Options

### Option 1 — Trunk-based, short branches, squash merge
- Good: matches small PRs; simple history; the enterprise standard for continuous delivery.
- Bad: needs discipline; unfinished work must stay unwired or hidden.

### Option 2 — GitFlow (`develop`, `release/*`, `hotfix/*`)
- Good: known in teams with planned releases.
- Bad: heavy for one person; long-lived branches; merge pain.

## Decision

We choose **trunk-based development with short branches and squash merge**.

Rules:
1. `main` is always green and demo-ready.
2. **One issue → one short branch → one small PR.** A branch lives hours to a few days. Branch naming is decided in J4.
3. **Squash merge only.** The PR title and description become the commit on `main`, in the agreed commit style (J2).
4. **Rebase on `main`** before merge if needed; no merge commits.
5. **Unfinished features** are not wired into the host program, or sit behind a configuration flag that is off by default.
6. **Branch protection on `main`** (ruleset): PR required, required status checks must pass (H4), linear history, no force pushes, branch deleted after merge. *Requires a public repo or a paid plan.*
7. **PR template** (`.github/pull_request_template.md`, created in Phase 1): "What / Why / How to test" + the definition-of-done checklist (ADR-0044).
8. The agent never pushes or merges unless the owner asks (`CLAUDE.md`).

## Consequences

- Good: small, reviewable changes; clean history; always-demoable `main`.
- Bad / trade-offs we accept: discipline to keep branches short.
- Follow-up work: J2 (commit style), J4 (issues and branch names), H4 (required checks), decide repo visibility (I3) before branch protection is set up.
