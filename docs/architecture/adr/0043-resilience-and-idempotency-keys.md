# ADR-0043: Resilience — standard handler everywhere, idempotency keys on writes

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question I2, [ADR-0013](0013-on-behalf-of-token-exchange.md), [ADR-0017](0017-own-yarp-gateway.md), [ADR-0025](0025-ai-risks-server-enforced-confirmation.md), [ADR-0032](0032-inbox-idempotency-retries-dlq.md), [ADR-0035](0035-change-detection-polling-de-cdc-bg.md), [ADR-0040](0040-embeddings-large-and-owner-dev-on-azure.md)

## Context

Network calls fail: timeouts, short outages, `429 Too Many Requests`, cold starts after scale to zero (ADR-0019). We need timeouts, retries and circuit breakers (a circuit breaker stops calling a failing service for a short time, so it can recover).

Retrying a **read** is safe. Retrying a **write** is not: if `POST /v1/claims/{id}/notes` times out, the note may already be saved, and a blind retry creates a second note.

## Options

### Option 1 — Retry reads only
- Good: simple.
- Bad: a short hiccup fails a write; the user must check by hand.

### Option 2 — Idempotency keys on writes
The client sends an `Idempotency-Key` header. The API stores the key with the first result and replays it for repeats.
- Good: writes become safe to retry. Well-known API pattern.
- Bad: one table and one endpoint filter (about half a day).

## Decision

We choose **the standard resilience handler on every outgoing HTTP client, and idempotency keys on every write**.

**Resilience handler** (`Microsoft.Extensions.Http.Resilience`, `AddStandardResilienceHandler`):

| Hop | Total timeout | Retries | Notes |
|---|---|---|---|
| MCP server → API / Worker search | 10 s | 3, exponential + jitter | Covers cold starts |
| MCP server → identity provider | 10 s | 2 | Tokens cached (ADR-0013) |
| Worker → DE blob / BG legacy | 30 s | 3 | Job has a 5-minute limit (ADR-0036) |
| Worker → embeddings | 60 s | 5, honour `Retry-After` | `429` means back off |
| Gateway (YARP) → backends | 30 s | **0** | The gateway never retries; callers do |

Rules:
1. **Retries only for safe calls:** `GET`, or any request that has an `Idempotency-Key` header. A custom "should retry" check enforces this.
2. **Circuit breaker** per client with the handler's defaults. When it is open, the MCP tool returns a clear "service temporarily unavailable, try again in a moment" error with the correlation id.

**Idempotency keys:**
3. The MCP server creates **one new key per tool call** (a GUID) and sends it on every write to the API. Retries of that call reuse the key.
4. The API stores keys in `idempotency.Requests`: `Key`, `UserId`, `Route`, `RequestHash`, `StatusCode`, `ResponseBody`, `CreatedAt`. Keys are scoped **per user**.
5. Same key + same request → return the stored response, write nothing.
6. Same key + different request body → `422` ("key reused with a different request").
7. Same key while the first request is still running → `409` (the client retries later).
8. Keys expire after **24 hours**.
9. The key check runs in the same transaction as the write and the outbox row (ADR-0009, ADR-0031).
10. Writes **without** a key are rejected with `400`. Every write must be retry-safe.

## Consequences

- Good: safe retries end to end. HTTP idempotency (this ADR) + message idempotency (ADR-0032) = no duplicates anywhere.
- Good: strong interview topic.
- Bad / trade-offs we accept: one more table and filter in the API.
- Follow-up work: tests for replay, key reuse with a different body, concurrent duplicates, and expiry.
