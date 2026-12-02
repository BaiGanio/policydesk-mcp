# Event-driven integration

## Sync or async?

- **Sync (REST):** the caller needs the answer now; short work. Example: "status of claim X".
- **Async (messages/events):** long work, many consumers of one change, the other system is slow or sometimes down, traffic spikes.

## Azure options

- **Service Bus** — business messages. Queues and topics, transactions, **dead-letter queue (DLQ)**, sessions for ordering.
- **Event Grid** — "something happened" notifications (blob created, resource changed).
- **Event Hubs** — big streams (telemetry), Kafka-compatible.

## The 4 hard parts

### 1. Idempotency — a message can arrive twice

~~~csharp
// Table ProcessedMessages(MessageId PK)
await using var tx = await db.Database.BeginTransactionAsync(ct);
var isNew = await db.Database.ExecuteSqlInterpolatedAsync(
    $"INSERT INTO ProcessedMessages (MessageId) SELECT {msg.MessageId} WHERE NOT EXISTS (SELECT 1 FROM ProcessedMessages WHERE MessageId = {msg.MessageId})", ct) == 1;
if (isNew) await HandleClaimUpdated(msg, ct);   // business change in the SAME transaction
await tx.CommitAsync(ct);
await receiver.CompleteMessageAsync(msg, ct);
~~~

### 2. Retries and the DLQ

Retry with backoff. After N failures the message goes to the **DLQ**. Someone must watch the DLQ (alert) and **replay** messages after a fix.

### 3. Ordering

Usually not needed. If needed: Service Bus **sessions** keyed by e.g. claim id. Or put a version number in the event and ignore older versions.

### 4. Outbox pattern

Save the DB change **and** the "event to send" in **one** DB transaction. A background worker sends the event. So you never change the DB and lose the event.

~~~text
 API request ──► [ DB transaction: UPDATE claims ... ; INSERT INTO outbox ... ] ──► commit
                                                                      │
 Outbox worker ── reads unsent rows ── publishes to Service Bus ── marks as sent
~~~
