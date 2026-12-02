# ADR-0045: Test-first where it pays off, test-after for wiring

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0052](0052-test-budget-and-carry-forward.md) (3–5 tests per task, the rest in a carry-forward issue)
- **Related:** open question I5, [ADR-0044](0044-definition-of-done.md), question I3, `CLAUDE.md` ("Tests prove behavior. Never weaken a test to make it pass.")

## Context

TDD (test-driven development) means: write a failing test, write the code that makes it pass, then clean up.

An AI agent writes most of the code; the owner reviews every diff. A wrong understanding of the behaviour is cheapest to catch **before** the code exists.

Some code has clear rules (domain logic, mapping, filters). Other code is wiring whose shape is only clear when it runs (endpoint setup, Aspire, Bicep, telemetry setup).

## Options

### Option 1 — Test-first where it pays off, test-after for wiring
- Good: tests define behaviour where it matters most; fast on plumbing.
- Bad: needs judgement about which kind of code it is.

### Option 2 — Strict TDD everywhere
- Good: maximum discipline.
- Bad: slow for config and infrastructure; such tests often test the framework, not our behaviour.

## Decision

We choose **test-first where it pays off, and test-after for wiring**.

**Test-first** (failing test before code):
- domain rules (for example "no notes on a closed claim")
- the chunker (ADR-0037)
- adapter mapping: dates, field names, codes (ADR-0034)
- idempotency keys and inbox rules (ADR-0032, ADR-0043)
- permission filters (ADR-0014, ADR-0039)
- MCP tool input validation and error messages (ADR-0023)
- outbox relay behaviour (ADR-0031)

**Test-after** (tests in the same PR, after the code):
- endpoint and DI wiring, Aspire AppHost, Bicep, OpenTelemetry setup, gateway routes.

**How the agent works on test-first items:**
1. First diff: **only the failing tests**, named after the behaviour (for example `AddNote_to_closed_claim_is_rejected`). The owner reviews that they describe the right behaviour.
2. Second diff: the code that makes them pass. Tests are not changed in this step without saying why.
3. Third (optional): refactor, tests stay green.

Rules:
- A test is never weakened to make it pass (`CLAUDE.md`). If a test is wrong, the PR says so and why.
- Bug fixes always start with a failing test that reproduces the bug.

## Consequences

- Good: early, cheap review of behaviour; tests match the issue's "what".
- Bad / trade-offs we accept: one extra review step on test-first items.
- Follow-up work: J3 adds the agent workflow to `CLAUDE.md` for Phase 1.
