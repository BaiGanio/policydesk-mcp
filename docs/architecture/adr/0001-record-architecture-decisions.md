# ADR-0001: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

This project exists to explore integration architecture. The reasons behind choices are as important as the code. Without a record, we forget why we chose something, and we cannot explain it later.

## Options

### Option 1 — ADRs in the repo (Markdown)
- Good: versioned with the code, reviewed in PRs, easy to read.
- Bad: needs discipline.

### Option 2 — No formal record (comments, chat)
- Good: no overhead.
- Bad: reasons get lost.

## Decision

We use **ADRs in `docs/architecture/adr/`**, in the format of `0000-template.md`.

## Consequences

- Every important decision gets an ADR before we implement it.
- An accepted ADR is changed only by a new ADR that supersedes it.
