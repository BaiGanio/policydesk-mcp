# ADR-0031: Outbox with a polling relay in the API

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question F3, [ADR-0002](0002-three-programs-modular-inside.md), [ADR-0009](0009-light-cqrs-plain-handlers-ef-core.md), [ADR-0029](0029-service-bus-basic-queues-only.md), [ADR-0030](0030-raw-azure-service-bus-sdk.md), questions F4, G2

## Context

When the API changes a claim, it must also publish an event. Saving to the database and sending to the broker are two systems. If we do both directly, a crash between them loses the event or sends an event for a change that was rolled back.

The **outbox pattern** solves this: the API writes the event to an `outbox` table **in the same transaction** as the change. A separate relay sends the rows to the broker later.

Fixed by earlier ADRs:
- The outbox lives in the API database and is written in the same transaction (ADR-0009, rule 3).
- The relay lives in the API. The Worker may not read the API database (ADR-0002).

Facts (checked on 2026-12-02): CDC (change data capture) works on Azure SQL serverless. It does not run while the database is paused and does not block auto-pause.

## Options

### Option 1 — Polling relay
A background service reads unsent rows every 1–2 seconds and sends them.
- Good: simple, reliable, easy to test and explain.
- Bad: up to ~2 seconds delay; small constant queries while the API runs.

### Option 2 — CDC-based relay
SQL Server records changes to the outbox table; the relay reads the change stream.
- Good: no polling on the table. Teaches CDC.
- Bad: more setup (CDC per table, SQL Server Agent locally), a few seconds of delay, harder to test.

## Decision

We choose **a polling relay in the API**.

Outbox table (`outbox.Messages`):

| Column | Meaning |
|---|---|
| `Id` (GUID) | Also the Service Bus `MessageId` (used for idempotency, F4) |
| `Type` | For example `ClaimNoteAdded.v1` |
| `Queue` | For example `claim-events` |
| `Subject` | For example the claim id |
| `Payload` | JSON body |
| `CorrelationId`, `TraceParent` | For tracing (QA-3) |
| `CreatedAt` | When the change happened |
| `SentAt` | `NULL` until sent |
| `Attempts`, `LastError` | For failed sends |

Rules:
1. The relay is a `BackgroundService` in the API. Every **1 second** (configurable) it takes up to **50** unsent rows, oldest first.
2. It reads with `UPDLOCK, READPAST` inside a short transaction, so two API replicas never send the same row at the same time.
3. It sends the batch, then sets `SentAt`. If sending fails, it increases `Attempts`, stores `LastError`, and tries again on the next round (with backoff after 5 attempts).
4. **At-least-once delivery:** a crash after sending but before `SentAt` is saved sends the row again. Consumers must be idempotent (F4).
5. Sent rows are deleted after **7 days** by a cleanup step in the same service.
6. Metrics: unsent row count and oldest unsent age (I1). An alert-worthy signal if the oldest row is older than 1 minute.

## Consequences

- Good: no lost events, no events for rolled-back changes.
- Bad / trade-offs we accept: up to ~1–2 s delay; duplicates are possible (handled in F4).
- **CDC is not lost:** G2 can make Country B's legacy system a small fake database read with CDC. That is the classic real-world use of CDC.
- Follow-up work: F4 (idempotent consumer), I1 (metrics).
