# ADR-0040: Embeddings — text-embedding-3-large in Azure, owner dev uses Azure too

- **Status:** Proposed
- **Date:** 2026-12-02
- **Amends:** [ADR-0038](0038-embeddings-ollama-local-azure-openai.md) (model choice and local provider rule)
- **Related:** open question G5, [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0020](0020-network-identity-is-the-perimeter.md)

## Context

ADR-0038 picked Ollama `bge-m3` locally and Azure OpenAI `text-embedding-3-small` in Azure. The owner wants:
1. Search on the owner's machine to behave **exactly** like Azure.
2. Better quality in Azure: the large model.

Facts (checked on 2026-12-02):
- Azure OpenAI embedding models are **cloud-only**. They cannot run locally. "Same model locally" means local code calls Azure OpenAI.
- `text-embedding-3-large`: up to 3072 dimensions; the API accepts `dimensions: 1024`. About **$0.13–0.16 per 1M tokens** depending on region (third-party figures). Retirement: Azure Government lists 2027-04-15; a third-party site lists 2028-02-09 for commercial Azure — **not confirmed**.
- Our corpus (~10 documents) costs **under €0.01** to embed with the large model.

## Options

### Option 1 — Owner's machine uses Azure OpenAI; visitors use Ollama
- Good: owner sees cloud behaviour locally. Visitors keep a free, offline demo.
- Bad: owner's local runs need internet and the Azure OpenAI resource.

### Option 2 — Azure uses `text-embedding-3-large`
- Good: better quality. Still under one cent.
- Bad: a slightly higher token price; retirement date less certain.

## Decision

The owner chose **both**.

1. **Azure:** `text-embedding-3-large` with `dimensions: 1024`. The SQL column stays `VECTOR(1024)` (ADR-0038, rule 2).
2. **Local, three provider modes** (configuration only, ADR-0038 rule 1):
   - `AzureOpenAI` — **owner's default**. Same model as Azure. Auth with the developer's own Entra login (`az login`, `DefaultAzureCredential`), role "Cognitive Services OpenAI User". No keys.
   - `Ollama` — **visitor default**. `bge-m3`, free, offline.
   - `Fake` — tests and CI (ADR-0038, rule 7).
3. The Azure OpenAI resource has **no fixed fee** (pay-per-token deployment only), so it may stay between sessions. Everything else follows the teardown rule.
4. **Paid OK (€0 rule):** the owner's approval in ADR-0038 extends to `text-embedding-3-large` and local dev use. Expected cost stays under €0.01 per month. The €1 budget alert stays.
5. The README says how to switch modes.

## Consequences

- Good: local search matches Azure on the owner's machine. Better quality.
- Bad / trade-offs we accept: owner's local runs need internet; retirement date to track.
- Follow-up work: H3 (resource, deployment, role assignment for the owner and the Worker identity).
