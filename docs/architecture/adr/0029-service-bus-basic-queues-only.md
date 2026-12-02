# ADR-0029: Azure Service Bus Basic, queues only

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question F1, [ADR-0005](0005-local-orchestration-aspire-after-spike.md) (spike S1), [ADR-0015](0015-secrets-user-secrets-managed-identity.md), [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0020](0020-network-identity-is-the-perimeter.md), questions F2, F3, F4, F5

## Context

The API publishes events (through an outbox). The Worker consumes them. Learning Service Bus in depth is a goal. The €0 rule applies.

Facts (checked on 2026-12-02; prices from a third-party site, Microsoft's page showed no numbers):
- **Basic:** queues only, no topics. About $0.05 per million operations. No base fee.
- **Standard:** queues and topics. A base fee per hour plus operations. Breaks €0.
- Believed Standard-only (not confirmed today): duplicate detection, sessions, transactions.
- **Local:** the Service Bus emulator runs in Docker with a SQL Server container. On Apple Silicon it runs through Rosetta. Spike S1 checks it.

All consumers live in one program (the Worker), so we do not need fan-out to many programs.

## Options

### Option 1 — Basic tier, queues only, emulator locally
- Good: about €0. Teaches peek-lock, retries, dead-letter queue, managed identity, outbox.
- Bad: no topics, duplicate detection or sessions.

### Option 2 — Standard tier
- Good: topics, duplicate detection, sessions.
- Bad: base fee. Needs the owner's paid OK.

## Decision

We choose **Service Bus Basic, queues only**, with the **Service Bus emulator** locally.

Rules:
1. **Queues only, everywhere.** The emulator supports topics, but we do not use them, so local matches Azure.
2. **First queues:** `claim-events` and `document-events`. One queue per kind of event. The message has a `type` property (for example `ClaimNoteAdded.v1`) so one consumer can route it.
3. **Duplicates** are handled by an idempotent consumer (F4), not by broker duplicate detection.
4. **Managed identity only** in Azure. Shared access keys off (ADR-0020).
5. **Max delivery count** and the dead-letter queue are configured per queue in infrastructure code (details in F4).

## Consequences

- Good: €0. Most of the "Service Bus in depth" goal is covered.
- Bad / trade-offs we accept: no topics/subscriptions. If a second program ever needs the same events, we need topics (Standard) or a second queue fed by the outbox.
- **Later, optional:** a short, timed Standard-tier experiment (topics, duplicate detection, sessions). Needs the owner's OK with the hourly price (€0 rule).
- Follow-up work: F2 (library), F3 (outbox), F4 (idempotency, retries, DLQ), F5 (events).
