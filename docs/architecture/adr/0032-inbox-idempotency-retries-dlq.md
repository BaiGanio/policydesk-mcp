# ADR-0032: Idempotent consumers with an inbox, retries, ordering and DLQ replay

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question F4, [ADR-0025](0025-ai-risks-server-enforced-confirmation.md), [ADR-0029](0029-service-bus-basic-queues-only.md), [ADR-0030](0030-raw-azure-service-bus-sdk.md), [ADR-0031](0031-polling-outbox-relay.md), QA-4

## Context

The outbox gives **at-least-once** delivery (ADR-0031): a message can arrive twice. Service Bus Basic has no duplicate detection and no sessions (ADR-0029), so order is not guaranteed either.

QA-4 promises: "A test sends the same message twice. The data changes only once."

The Notifier sends a (fake) email. An email is outside our database, so it cannot share a transaction with our data.

## Options (duplicates)

### Option 1 — Inbox table + idempotency keys
- Good: works for every handler, including side effects like email. Easy to test.
- Bad: one more table and a cleanup job.

### Option 2 — Only naturally idempotent handlers (upserts)
- Good: no inbox table.
- Bad: does not work for side effects. Each handler needs its own trick.

## Decision

We choose **an inbox table with idempotency keys**, plus the retry, ordering and replay rules below.

**Idempotency:**
1. Table `inbox.ProcessedMessages` in the Worker database: `MessageId`, `Handler`, `Status` (`Pending`/`Done`), `ReceivedAt`, `DoneAt`. Unique key: (`MessageId`, `Handler`).
2. **Data-only handler:** insert the inbox row and change the data **in one transaction**. A duplicate hits the unique key → skip and complete the message.
3. **Handler with an external side effect (email):**
   1. Insert the inbox row as `Pending` (a duplicate of a `Done` row → skip).
   2. Call the external system with **`MessageId` as the idempotency key** (the fake mailbox drops a second email with the same key).
   3. Mark the row `Done`.
   - A crash between 2 and 3 retries with the same key, so the customer still gets one email.
4. Inbox rows older than **14 days** are deleted.

**Retries:**
5. **Max delivery count = 5** per queue (set in infrastructure code). Then the broker dead-letters the message.
6. Inside one delivery, no extra retry loops. Temporary errors → abandon (ADR-0030); the broker retries.

**Ordering:**
7. Order is **not** guaranteed. Handlers must cope:
   - Events carry `OccurredAt` and, where it matters, an entity version.
   - A handler ignores an event older than the state it already knows (for example an old `ClaimStatusChanged`).

**Dead-letter queue and replay:**
8. A small command-line tool, `policydesk-dlq`, with `list`, `show <id>` and `replay --queue <name> [--id <id>]`. Replay sends the message back to its queue with the same `MessageId` (the inbox keeps it safe).
9. The tool is for operators only. It is **not** an MCP tool (ADR-0025, rule 9).
10. Metric: dead-letter count per queue (I1).

## Consequences

- Good: QA-4 is testable: send twice → one data change, one email.
- Good: strong interview story: at-least-once + idempotent consumer = effectively once.
- Bad / trade-offs we accept: an inbox table, cleanup, and a CLI tool to maintain.
- Follow-up work:
  - Tests: duplicate message, out-of-order messages, poison message to DLQ, replay.
  - The fake mailbox must support an idempotency key (or we wrap it).
  - F5: events carry `OccurredAt` and versions.
