# ADR-0009: Light CQRS with plain handlers and EF Core

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open questions A5, C3 (data access), [ADR-0006](0006-sql-server-everywhere.md), [ADR-0008](0008-vertical-slices-per-module.md), question F2

## Context

CQRS (Command Query Responsibility Segregation) means commands (change data) and queries (read data) use separate code paths.

ADR-0008 already says: one slice = one command or one query. Open points:
- How far do we take CQRS?
- How does an endpoint call its handler?
- Which data access library do we use?

Priority: time to a working demo. No license risk.

Facts (checked on 2026-12-02):
- MediatR is commercial since v13. It is free under a community license for organisations and people under $5M yearly revenue, with a registered license key. The last fully open version is 12.5.0.
- A free source-generator alternative ("Mediator") exists. Last stable version 3.0.1. License believed MIT, not confirmed.

**Full CQRS** (a separate read database, or event sourcing) is out of scope. It costs weeks and adds nothing to the demo.

## Options

### Option 1 — Plain handler classes
The endpoint gets the handler from dependency injection and calls it.
- Good: nothing new to learn. No license. "Go to definition" lands in the handler.
- Good: no lock-in before we pick a messaging library (F2), which may bring its own handler style.
- Bad: no pipeline behaviours. We write a few endpoint filters ourselves.

### Option 2 — A mediator library
The endpoint sends a command object. The library finds the handler.
- Good: common in enterprise code. One pipeline for validation, logging, transactions.
- Bad: an extra layer that hides the handler. MediatR needs a license key.

## Decision

We choose **light CQRS with plain handler classes**, because it is the fastest path to the demo, with no license risk.

```csharp
app.MapPost("/v1/claims/{id}/notes",
    (string id, AddNoteRequest req, AddNoteHandler handler, CancellationToken ct)
        => handler.Handle(id, req, ct));
```

Rules:
1. **One database.** Commands and queries use the same tables. No separate read store.
2. **One handler class per slice.** Registered in dependency injection. Called directly by the endpoint (or the message consumer).
3. **Commands** load the domain model with EF Core, call domain methods, then save. Outbox rows are saved in the same transaction.
4. **Queries** use EF Core with `AsNoTracking()` and `.Select(...)` straight into a small DTO. Queries never load the full domain model.
5. **Cross-cutting work** (validation, logging, transaction scope) goes in endpoint filters. Tracing comes from OpenTelemetry.
6. **Data access is EF Core.** Dapper is allowed for one query only if EF Core is too slow or too hard for it. The PR explains why. No new ADR needed.

## Consequences

- Good: simple code to read and review. No licenses to manage.
- Bad / trade-offs we accept: a few hand-written endpoint filters instead of pipeline behaviours.
- Follow-up work:
  - **After the working demo (optional):** try a mediator library (for example MediatR) as a learning step. Compare it with plain handlers. If we keep it, write a new ADR and check the license first.
  - F2: if the messaging library has its own handler model, align message consumers with rule 2.
