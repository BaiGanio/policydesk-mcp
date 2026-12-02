# ADR-0035: Change detection — polling for DE, CDC on a fake legacy database for BG

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question G2, [ADR-0006](0006-sql-server-everywhere.md), [ADR-0019](0019-azure-container-apps-consumption.md), [ADR-0020](0020-network-identity-is-the-perimeter.md), [ADR-0031](0031-polling-outbox-relay.md), [ADR-0034](0034-connector-adapters-common-document-model.md), question G3

## Context

Each connector must find documents that were created, updated or deleted since its last run (ADR-0034, `GetChangesSince`).

CDC (change data capture) is a learning goal. SQL Server records every change of a tracked table in change tables; a reader asks "what changed between log position A and B?". Facts (checked on 2026-12-02): CDC works on Azure SQL serverless; it does not run while the database is paused and does not block auto-pause.

Event Grid can push "blob changed" events (free tier: 100,000 operations per month), but has no local emulator.

## Options (for BG)

### Option 1 — Fake legacy BG system with its own database, read with CDC
- Good: CDC in its classic real-world use: "the legacy API has no change feed, so we read its database changes". Strong interview story. €0.
- Bad: about 1–2 extra days; one more moving part.

### Option 2 — Polling a `GET /changes?since=` endpoint
- Good: simplest.
- Bad: no CDC anywhere in the project.

## Decision

**DE — polling blob storage:**
1. List blobs; compare each blob's `ETag` and last-modified time with the stored checkpoint. New or changed → `created` / `updated`. Missing → `deleted`.
2. Locally: Azurite. In Azure: a storage account (managed identity, keys off, ADR-0020).

**BG — a fake legacy system, read with CDC:**
3. A small fake "legacy BG system" lives in the repo as a **test double of an external system**, not as part of PolicyDesk: `fakes/LegacyBg/`. It has:
   - an HTTP service that serves document content (with Bulgarian field names and its own quirks);
   - its own SQL database (`legacy_bg`), with CDC enabled on the documents table.
4. Connector BG reads net changes with the CDC functions between two log sequence numbers (LSNs). The **checkpoint is the last LSN** read.
5. **CDC retention gap:** if the stored LSN is older than the oldest LSN CDC still keeps (cleanup removes old changes), the connector does a **full resync** of BG and logs it.
6. Connector BG reads the legacy database **read-only**, with its own identity (managed identity in Azure, ADR-0020; local login via user-secrets, ADR-0015).
7. Locally: SQL Server Agent is on in the legacy database container (CDC needs it). In Azure: a separate free-offer Azure SQL database (the offer allows 10).

**Later, optional:** Event Grid push for DE as a second change-detection style (free tier; no local emulator).

## Consequences

- Good: two styles of change detection — polling and CDC — each where it fits. CDC learned in its real use case.
- Bad / trade-offs we accept: one more fake system, one more database; CDC setup and the retention gap to handle.
- **Amends ADR-0010:** new top-level folder `fakes/` for simulated external systems.
- Follow-up work: G3 (when connectors run), README diagram update, tests for the full-resync path.
