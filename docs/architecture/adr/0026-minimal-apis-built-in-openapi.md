# ADR-0026: Minimal APIs with built-in OpenAPI

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question C1, [ADR-0008](0008-vertical-slices-per-module.md), [ADR-0009](0009-light-cqrs-plain-handlers-ef-core.md), [ADR-0010](0010-one-solution-repo-layout.md), questions C2, C4

## Context

The API and the Worker's search endpoint need an HTTP style and an OpenAPI document. OpenAPI feeds APIM (ADR-0016), the contract checks (ADR-0010) and the docs.

Code is organised in vertical slices (ADR-0008), one handler per slice (ADR-0009).

## Options

### Option 1 — Minimal APIs + built-in OpenAPI
- Good: each slice maps its own endpoint. Less code. Modern .NET default.
- Good: `Microsoft.AspNetCore.OpenApi` (built in since .NET 9) generates the document. No extra library.
- Bad: no controller base class; small helpers instead.

### Option 2 — Controllers
- Good: well known in older enterprise code.
- Bad: one controller groups many features. Works against slices. Bigger diffs.

## Decision

We choose **Minimal APIs with built-in OpenAPI**.

Rules:
1. **Each slice maps its own endpoint** in `<Feature>Endpoint.cs`, as an extension method. The module has one `Map<Module>Endpoints()` that calls them.
2. **Route groups** per module and version (for example `/v1/claims`). Auth and filters are set on the group.
3. **Typed results** (`Results<Ok<ClaimDto>, NotFound, ValidationProblem>`), so OpenAPI shows every response.
4. **Errors use Problem Details** (RFC 9457), the standard JSON error format.
5. **OpenAPI** from `Microsoft.AspNetCore.OpenApi`. The document is written to a file at build time and checked in CI (C4, I3).
6. A browser UI to try the API is allowed **locally only**.

## Consequences

- Good: slices stay small. OpenAPI is always in sync with the code.
- Bad / trade-offs we accept: no controller conventions.
- Follow-up work: C2 (versioning), C4 (contract-first or code-first).
