# ADR-0006: SQL Server everywhere (local and Azure)

- **Status:** Accepted
- **Date:** 2026-12-02
- **Clarification (2026-12-02):** "one server" means one SQL Server with **one database per program** (API, Worker), as [ADR-0002](0002-three-programs-modular-inside.md) rule 3 requires. The Azure SQL free offer allows up to 10 free databases.
- **Related:** open questions C3, G5, [ADR-0005](0005-local-orchestration-aspire-after-spike.md) (spike S1)

## Context

We need one database for policy and claim data. We also need to store document chunks with vectors (embeddings) for search.

Cost rule: the demo must not pay for a database in Azure. Azure SQL Database has a free offer with no end date (checked on 2026-12-02):
- Each database gets 100,000 vCore-seconds of compute, 32 GB of data and 32 GB of backup per month.
- Up to 10 free databases per subscription.
- When the free compute runs out, the database pauses. The first query after a pause is slow (about a minute).

Vector facts (checked on 2026-12-02):
- Azure SQL: the `VECTOR` type and `VECTOR_DISTANCE` are GA since June 2025. The DiskANN vector index is GA since Sep 2026.
- EF Core 10+ supports vectors with `SqlVector<float>` and `EF.Functions.VectorDistance(...)`. Locally, this needs SQL Server 2025.
- **Not confirmed:** that the `VECTOR` type works on the free serverless offer.

Local machine: the SQL Server container is supported only on x86-64 CPUs. On an Apple Silicon Mac it runs through Rosetta emulation, "not tested or supported". Some users report problems with the 2025 image on new macOS versions.

SQL Server is the owner's strongest skill.

## Options

### Option 1 — SQL Server everywhere
Local: SQL Server 2025 container. Azure: Azure SQL Database free offer.
- Good: no database cost in Azure. One engine for data and vectors. Strongest owner skill.
- Bad: big local image. It runs emulated on Apple Silicon.

### Option 2 — PostgreSQL everywhere
Local: PostgreSQL + pgvector container. Azure: Azure Database for PostgreSQL.
- Good: small native image. pgvector is widely used.
- Bad: costs money in Azure while it runs.

A mix (PostgreSQL locally, SQL Server in Azure) was rejected. Tests would run on another engine than production. That breaks QA-4.

## Decision

We choose **SQL Server everywhere**, because it costs nothing in Azure and uses one engine for data and vectors.

Rules:
- One database server. One schema per module (ADR-0002, rule 1). Example: `claims`, `policies`, `outbox`, `search`.
- Tests run against a real SQL Server 2025 container (Testcontainers), never an in-memory fake.
- Before a live demo, run one query to wake the Azure database.

### Vector search: exact, no index

Search uses **exact search**: SQL computes the distance from the question to every allowed chunk, then takes the top results.

```sql
SELECT TOP 5 ChunkId, Text
FROM search.Chunks
WHERE AllowedGroup IN (@groups)
ORDER BY VECTOR_DISTANCE('cosine', Embedding, @q);
```

Why:
- Our data is small (about 10 documents, a few hundred chunks). Exact search takes a few milliseconds.
- Results are always exactly correct.
- It behaves the same on SQL Server 2025 and Azure SQL. (Vector indexes are GA in Azure SQL, but EF Core docs call them experimental in SQL Server.)
- The permission filter (G6) is simple. With an approximate index, a filter can remove most of the top results.

We do **not** use a DiskANN index (an approximate "neighbour map" for millions of vectors) in the first version.

## Consequences

- Good: zero database cost in Azure. Vector search without a second store.
- Bad / trade-offs we accept: slow local start on Apple Silicon. A paused free database can delay the first demo call.
- Follow-up work — add to **spike S1**:
  1. The SQL Server 2025 container starts on the owner's Mac and runs a `VECTOR_DISTANCE` query through EF Core.
  2. A free-offer Azure SQL database accepts a `VECTOR` column and a `VECTOR_DISTANCE` query. Delete it after.
  - If one fails: a new ADR, and we switch to PostgreSQL.
- **Later learning step (optional):** load about 50,000 fake chunks, add a DiskANN index, and compare speed and result quality with exact search. New ADR if we keep the index.
- **Fallback for search only:** if SQL Server vectors do not work as expected (spike S1 or later), move **only the Search module's store** to PostgreSQL + pgvector. Policy and claim data stay on SQL Server. This is cheap because the Search module owns its data (ADR-0002, rule 1). Cost: one more local container, and a paid database in Azure. Needs a new ADR.
- Data access (EF Core or Dapper) is decided in A5 (CQRS).
- The embedding provider is still open in G5.
