# ADR-0037: Markdown first, chunk by headings with a size cap

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question G4, [ADR-0006](0006-sql-server-everywhere.md), [ADR-0034](0034-connector-adapters-common-document-model.md), questions G5, G6

## Context

Ingestion cuts each document into **chunks**. Each chunk gets its own vector (embedding), so search can return the exact paragraph that answers a question. Chunk quality decides answer quality.

Our documents are insurance terms in German and Bulgarian, with numbered sections. Users and agents want answers like "Section 4.2 covers lost luggage".

A **token** is the unit an embedding model reads (about ¾ of an English word; often less for German and Bulgarian).

## Options

### Option 1 — Cut by headings, with a size cap
- Good: chunks follow the document's meaning. Section references are possible.
- Bad: a little more code.

### Option 2 — Fixed-size windows
- Good: simplest.
- Bad: chunks cut clauses in half. No clear section references.

## Decision

We choose **Markdown first, cut by headings, with a size cap**.

Rules:
1. **Formats:** Markdown only in the first version. PDF later, with a free parser library (own ADR).
2. **One chunk per section** under a heading (any level).
3. **Size cap:** a section longer than the cap is split at paragraph boundaries, then at sentence boundaries, with an overlap. **Start values:** cap ≈ 400 tokens, overlap ≈ 40 tokens. The final values follow the embedding model's limit (G5).
4. **Very small sections** (under ~50 tokens) are merged with the next section under the same parent heading.
5. **Heading path:** every chunk stores its path, for example `Reiseversicherung › Abschnitt 4 › Gepäckverlust`. The path is put in front of the chunk text **before embedding**, and returned in search results.
6. **Chunk id:** `{documentId}:{version}:{index}`. On a document update, Ingestion deletes all chunks of the old version and inserts the new ones in one transaction (ADR-0006, `search` schema).
7. **Metadata per chunk:** document id, version, country, language, product, heading path, allowed groups (G6).
8. **Tests:** golden-file tests with a sample German and a sample Bulgarian document: expected chunk count, paths, and no chunk over the cap.

## Consequences

- Good: better answers and quotable section references.
- Bad / trade-offs we accept: a custom splitter to maintain.
- Follow-up work: G5 (final token limits), G6 (allowed groups per chunk), PDF support later.
