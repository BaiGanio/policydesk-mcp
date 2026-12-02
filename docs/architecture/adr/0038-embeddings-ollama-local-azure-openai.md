# ADR-0038: Embeddings — Ollama locally, Azure OpenAI in Azure

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0040](0040-embeddings-large-and-owner-dev-on-azure.md) (Azure uses `text-embedding-3-large`; owner dev may use Azure OpenAI)
- **Related:** open question G5, [ADR-0006](0006-sql-server-everywhere.md), [ADR-0015](0015-secrets-user-secrets-managed-identity.md), [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0020](0020-network-identity-is-the-perimeter.md), [ADR-0037](0037-markdown-heading-chunking.md)

## Context

Ingestion and Search need an embedding model that turns German and Bulgarian text into vectors.

Facts (checked on 2026-12-02):
- **Azure OpenAI `text-embedding-3-small`:** about **$0.02 per 1 million tokens** (third-party figure; Microsoft's page showed no numbers). Native size 1536; the API can return fewer dimensions. Microsoft's retirement schedule lists it as GA, retiring **2028-02-09** (other copies show 2027-04-15). Max input about 8,000 tokens.
- **Ollama `bge-m3`:** multilingual, **1024** dimensions, 8,192-token context, MIT license, about **1.2 GB** download.
- Our corpus is about 10 documents. Embedding all of it costs **less than one cent**.

## Options

### Option 1 — A small model inside the Worker (ONNX)
- Good: €0, offline, identical everywhere.
- Bad: lower quality; bigger image; tokenizer support in .NET not confirmed.

### Option 2 — Ollama locally, Azure OpenAI in Azure
- Good: better quality; the common enterprise setup; managed identity in Azure.
- Bad: paid (tiny); two different models; a big local download.

## Decision

We choose **Ollama (`bge-m3`) locally and Azure OpenAI (`text-embedding-3-small`) in Azure**.

**Paid resource — owner's explicit OK (€0 rule, ADR-0016):** granted on 2026-12-02 for Azure OpenAI embeddings, pay-per-token only, expected **under €0.01 per month**. No provisioned (fixed-fee) deployment. The €1 budget alert stays.

Rules:
1. **One interface:** `IEmbeddingGenerator<string, Embedding<float>>` (Microsoft.Extensions.AI). Two implementations, picked by configuration. Exact packages are chosen at implementation time.
2. **Same vector size everywhere: 1024.** `bge-m3` gives 1024. For Azure OpenAI we request `dimensions: 1024`. The SQL column is `VECTOR(1024)` in every environment.
3. **Each environment has its own index.** Vectors from different models are never mixed or copied between environments. Changing the model means a full re-embed (Ingestion supports a "re-index all" command).
4. Every chunk row stores the **model name and version** that made its vector. Search refuses to compare vectors from a different model.
5. **Azure auth:** managed identity only (role "Cognitive Services OpenAI User"); API keys off (ADR-0020).
6. **Chunk cap stays ~400 tokens** (ADR-0037). Both models accept much more; smaller chunks give more precise search.
7. **Tests and CI:** unit and integration tests use a **deterministic fake embedding generator** (same text → same vector). No 1.2 GB download in CI. Real Ollama runs only locally and in an optional end-to-end job.
8. **Demo:** `./demo/prepare.sh` pre-pulls `bge-m3` (ADR-0005 demo rules).
9. Track the model retirement date. A replacement model is a new ADR plus a re-index.

## Consequences

- Good: good multilingual quality; real enterprise setup with managed identity.
- Bad / trade-offs we accept: a tiny paid service; local and cloud results differ slightly; a 1.2 GB local download.
- Follow-up work: G6 (permission filter in search), H3 (Azure OpenAI resource and role assignment), README diagram update.
