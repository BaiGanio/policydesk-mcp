# Connectors and RAG ingestion

## Connectors — one interface, one adapter per source

~~~csharp
public interface IPolicyDocumentSource
{
    string Country { get; }                         // "DE", "BG", ...
    IAsyncEnumerable<SourceDocument> GetChangedSince(DateTimeOffset since, CancellationToken ct);
}

public sealed record SourceDocument(
    string SourceId, string Country, string Title, string Language,
    string MimeType, Stream Content, DateTimeOffset ModifiedAt,
    IReadOnlyList<string> AllowedGroups);          // access rights travel WITH the document

public sealed class GermanyBlobSource   : IPolicyDocumentSource { /* Blob Storage */ }
public sealed class BulgariaLegacySource : IPolicyDocumentSource { /* legacy HTTP/SOAP */ }
~~~

- **Canonical model** (`SourceDocument`): all sources map to ONE shape. Differences live only in the adapter.
- **Config per source:** date formats, languages, encodings, field mapping — in config, not `if (country == "BG")`.
- **Regulation:** some data must stay in its country → tag it, filter it, maybe a separate index.
- **Decoupled:** adapters push to a queue; the pipeline reads the queue. A slow source does not block the others.

## RAG ingestion pipeline

1. **Discover changes** (connector).
2. **Parse:** Markdown / PDF / Word → text. Scanned PDFs → OCR. Keep headings and tables.
3. **Chunk:** ~500 tokens, ~10–15% overlap, split on headings. Keep the heading path in each chunk.
4. **Metadata:** source id, country, language, doc type, date, version, **allowed groups**.
5. **Embed → store** (pgvector or Azure AI Search).
6. **Access rights at query time:** filter by the user's groups **in the search query**. Never rely on the prompt for security.
7. **Freshness:**
   - **Delete** chunks of deleted documents.
   - **Re-index** changed documents: compare a hash; delete old chunks, add new.
   - Permission changes must update metadata too.

## pgvector example

~~~sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
  id          bigserial PRIMARY KEY,
  doc_id      text NOT NULL,
  acl_group   text NOT NULL,
  content     text NOT NULL,
  embedding   vector(768) NOT NULL
);
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);

SELECT id, doc_id, content, 1 - (embedding <=> $1) AS similarity
FROM chunks
WHERE acl_group = ANY($2)
ORDER BY embedding <=> $1
LIMIT 20;
~~~

## ETL vs CDC

- **ETL (batch):** on a schedule, "give me what changed since last run". Simple. Data can be hours old.
- **CDC (Change Data Capture):** the database streams each insert/update/delete as an event (e.g. SQL Server CDC, Debezium → Kafka / Event Hubs). Near real-time. More moving parts.
- **Choose by need:** policy documents change rarely → scheduled ETL is fine. Claim status changes often → don't index it; let the agent call a **live tool**.
