# ADR-0049: One SemVer version for the whole repo, releases per milestone

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question J5, [ADR-0002](0002-three-programs-modular-inside.md), [ADR-0010](0010-one-solution-repo-layout.md), [ADR-0019](0019-azure-container-apps-consumption.md), [ADR-0027](0027-url-path-versioning.md), [ADR-0047](0047-conventional-commits.md), [ADR-0048](0048-github-issues-milestones-board.md)

## Context

Each milestone ends with a demo (ADR-0048). We want a named, reproducible state for every demo, release notes, and container images that Azure can deploy by version.

All four programs live in one solution and ship together (ADR-0010).

## Options

### Option 1 — One version for the whole repo
- Good: simple; matches the one-solution repo.
- Bad: a change in one program bumps the version of all.

### Option 2 — One version per program
- Good: ready for separate deploys after a split (ADR-0002).
- Bad: four version lines for programs that always ship together.

## Decision

We choose **one SemVer version for the whole repo**. SemVer is `MAJOR.MINOR.PATCH`.

Rules:
1. Tags on `main` only: `v0.1.0`, `v0.2.0`, …
2. **One minor version per milestone.** The first demo is `v0.1.0`. Fixes between milestones are patch versions (`v0.1.1`). `v1.0.0` = the full plan is done.
3. Every tag gets a **GitHub Release**. Release notes are generated from Conventional Commits (ADR-0047), grouped as Features, Fixes, Breaking changes.
4. **Container images** go to GitHub Container Registry (ADR-0019) with two tags: the version (`0.2.0`) and the commit SHA. Azure deploys a version, never `latest`.
5. The **HTTP API version** (`/v1`, ADR-0027) is separate from the release version.
6. Tagging is an outward action: done only when the owner asks.
7. **After a microservices split** (ADR-0002 follow-up), per-program versions get a new ADR.

## Consequences

- Good: each demo maps to one tag, one release, one set of images.
- Bad / trade-offs we accept: version bumps for programs that did not change.
- Follow-up work: H4 (release workflow: build images, generate notes).
