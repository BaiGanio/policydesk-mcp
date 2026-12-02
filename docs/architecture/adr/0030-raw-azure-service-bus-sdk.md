# ADR-0030: Raw Azure Service Bus SDK, no messaging framework

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question F2, [ADR-0009](0009-light-cqrs-plain-handlers-ef-core.md), [ADR-0029](0029-service-bus-basic-queues-only.md), questions F3, F4

## Context

We need code to send and receive Service Bus messages. Learning Service Bus in depth is a goal. We use Basic tier, queues only (ADR-0029). Handlers are plain classes (ADR-0009).

Facts (checked on 2026-12-02):
- MassTransit v9 is commercial. Out.
- MassTransit and Rebus use topics for publish/subscribe, which Basic does not have.
- Wolverine is an open-source .NET messaging library with an Azure Service Bus transport and a built-in outbox. License believed MIT, not confirmed. Not confirmed: its outbox on Basic with queues only.

## Options

### Option 1 — Raw Azure SDK (`Azure.Messaging.ServiceBus`)
- Good: shows Service Bus directly: peek-lock, complete, abandon, dead-letter, delivery count.
- Good: works with Basic and queues. No license. Consumers call plain handlers (ADR-0009).
- Bad: we write the outbox relay, retries and idempotency ourselves (about 1–2 extra days).

### Option 2 — Wolverine
- Good: outbox, retries and dead-lettering built in. Faster first event.
- Bad: hides the Service Bus details we want to learn. Own handler model. Basic-tier fit not confirmed.

## Decision

We choose **the raw Azure SDK**, `Azure.Messaging.ServiceBus`, with a thin layer of our own.

Our own pieces (kept small):
1. **Outbox relay** (in the API): reads unsent outbox rows and sends them with `ServiceBusSender`. Details in F3.
2. **Consumer host** (in the Worker): one `ServiceBusProcessor` per queue, **peek-lock** mode, auto-complete **off**. It reads the `type` property and calls the matching plain handler class.
3. **Settlement rules:**
   - Handler succeeds → `CompleteMessageAsync`.
   - Temporary error → `AbandonMessageAsync` (Service Bus retries until max delivery count, then dead-letters).
   - Poison message (cannot be parsed, unknown type, validation fails) → `DeadLetterMessageAsync` with a reason. No retries.
4. **Envelope:** every message has `MessageId` (= outbox row id), `CorrelationId`, `type`, `Subject` (for example the claim id) and a JSON body. Trace context goes in application properties (W3C `traceparent`), so one trace spans the hop (QA-3).
5. **Clients authenticate with managed identity** in Azure, emulator connection string locally (ADR-0015).

## Consequences

- Good: full understanding of the broker. Strong interview story.
- Bad / trade-offs we accept: we own retry, outbox and idempotency code. Tests must cover them.
- Interview line: "I built the outbox and the idempotent consumer by hand to understand them. In a team, I would compare that with a library such as Wolverine."
- Follow-up work: F3 (outbox), F4 (idempotency, retries, DLQ, replay).
