# ADR-0033: First events, "fat enough" payloads

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question F5, [ADR-0010](0010-one-solution-repo-layout.md), [ADR-0025](0025-ai-risks-server-enforced-confirmation.md), [ADR-0028](0028-code-first-committed-contracts.md), [ADR-0029](0029-service-bus-basic-queues-only.md), [ADR-0030](0030-raw-azure-service-bus-sdk.md), [ADR-0032](0032-inbox-idempotency-retries-dlq.md)

## Context

We need the first events, and a rule for what goes inside them. Two common styles:
- **Event notification (thin):** the event says *what happened* with ids only. Consumers call the producer for details.
- **Event-carried state transfer (fat):** the event carries the data consumers need. Consumers do not call back.

Forces: the Worker should keep working when the API is down; personal data must be minimal (ADR-0025); every event field is a contract (ADR-0028).

## Options

### Option 1 — "Fat enough" events
The event carries exactly the fields its known consumers need, no more.
- Good: no runtime coupling; the Notifier never calls the API; no extra auth path.
- Bad: personal data travels in messages; bigger contracts; consumers may act on slightly old data.

### Option 2 — Thin events (ids only)
- Good: no personal data in messages; consumers read fresh data; small contracts.
- Bad: runtime coupling; the Worker needs permission to call the API; notifications stop when the API is down; one extra HTTP call per event.

## Decision

We choose **"fat enough" events**.

**First events:**

| Event | Queue | Producer | Consumer | Status |
|---|---|---|---|---|
| `ClaimNoteAdded.v1` | `claim-events` | API (outbox) | Notifier | First |
| `DocumentChanged.v1` | `document-events` | Connector DE / BG (Worker) | Ingestion (Worker) | First |
| `ClaimStatusChanged.v1` | `claim-events` | API (outbox) | Notifier | Later — needs a status-change write tool first |

**Example body** (`ClaimNoteAdded.v1`; envelope fields are message properties, ADR-0030):

```json
{
  "claimId": "CLM-2026-000123",
  "policyId": "POL-0042",
  "noteId": "9f1c2e7a-6b1d-4c1e-9d55-1f0a3c2b7e10",
  "occurredAt": "2026-12-02T10:15:00Z",
  "claimVersion": 7,
  "addedBy": "user-7f3a",
  "customer": { "displayName": "Mila Petrova", "email": "mila.petrova@example.test" }
}
```

`DocumentChanged.v1` carries: `documentId`, `country`, `language`, `changeType` (`created` / `updated` / `deleted`), `version`, `allowedGroups`, `occurredAt`, and a **pointer** to the content (not the content itself; see rule 4).

Rules:
1. **Only fields a known consumer needs.** Adding a field needs a consumer that uses it.
2. **No note text** in `ClaimNoteAdded` (it may hold personal data; the email says "a note was added").
3. **Minimal personal data:** display name and email only, and all fake. `policydesk-dlq show` masks them by default.
4. **Large data goes by reference** ("claim check" pattern): `DocumentChanged` points to the document; Ingestion fetches the content from the connector's store.
5. Every event has `occurredAt` and an entity version (ADR-0032, ordering).
6. Event names: `<Entity><PastTenseVerb>.v<N>`. A breaking change gets a new version (ADR-0010, ADR-0028).
7. Message time-to-live: **7 days** on both queues.

## Consequences

- Good: the Worker works when the API is down. No Worker → API auth path.
- Bad / trade-offs we accept: personal data in messages (fake, minimal, masked); consumers may see data as of the event, not as of now.
- Follow-up work: committed JSON examples per event (ADR-0028); `ClaimStatusChanged` after the demo.
