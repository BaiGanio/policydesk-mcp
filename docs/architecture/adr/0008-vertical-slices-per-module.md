# ADR-0008: Vertical slices inside each module

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question A2, [ADR-0002](0002-three-programs-modular-inside.md), question A5 (CQRS)

## Context

ADR-0002 splits each program into modules (for example Claims, Policies). We must decide how code is organised **inside** a module.

The owner's priorities:
- Follow enterprise best practice.
- Complexity is fine. **Time to a finished demo** is what matters.
- Small diffs and small PRs.

## Options

### Option 1 — Vertical slices, one project per module
Each feature is one folder with its endpoint, handler and request/response types. A module has two projects: the module and its `Contracts`.
- Good: one feature = one folder = one small diff.
- Good: about 2 projects per module.
- Good: each slice is one command or one query. It fits CQRS (A5).
- Good: a common enterprise pattern, often used together with modular monoliths.
- Bad: inside a module, the compiler does not stop one slice from using another. Architecture tests must check it.

### Option 2 — Clean Architecture per module
Each module has `Domain`, `Application`, `Infrastructure` and `Contracts` projects.
- Good: well known. The compiler forces the dependency direction.
- Bad: about 12+ projects for 3 modules. One small feature touches 3–4 projects. More ceremony, slower to the demo.

## Decision

We choose **vertical slices, one project per module**, because it gives smaller diffs and a faster path to the demo. We keep the best part of Clean Architecture: a pure domain.

Layout of one module:

```
src/Modules/Claims/PolicyDesk.Claims/
  Features/
    AddNote/     AddNoteEndpoint.cs  AddNoteHandler.cs  AddNoteRequest.cs
    GetClaim/    GetClaimEndpoint.cs GetClaimHandler.cs ClaimDto.cs
  Domain/        Claim.cs  ClaimNote.cs
  Data/          ClaimsDbContext.cs  ClaimConfiguration.cs
src/Modules/Claims/PolicyDesk.Claims.Contracts/
                 ClaimNoteAdded.cs
```

The host programs (`PolicyDesk.Api`, `PolicyDesk.McpServer`, `PolicyDesk.Worker`) only wire modules together. Exact names are decided in A3.

Rules:
1. **One slice = one command or one query.**
2. **Business rules live in `Domain/`.** Domain classes are plain C#: no EF Core attributes, no ASP.NET types. EF mapping lives in `Data/` (`IEntityTypeConfiguration`).
3. **A slice does not use another slice.** Shared logic moves to `Domain/`.
4. **Other modules reference only `*.Contracts`.** The compiler checks this (ADR-0002, rule 2).
5. **Architecture tests check:**
   - `Domain/` has no reference to EF Core or ASP.NET.
   - Slices do not reference other slices.
   - Modules reference only other modules' `Contracts`.

## Consequences

- Good: a new feature is one folder and one small PR.
- Good: a clean domain, as in Clean Architecture, without the extra projects.
- Bad / trade-offs we accept: rules 3 and 5 depend on architecture tests, not the compiler.
- Follow-up work:
  - A5: how commands and queries are dispatched (mediator library or plain classes), and EF Core vs Dapper.
  - A3: repo layout and project names.
  - I3: pick the architecture test library.
