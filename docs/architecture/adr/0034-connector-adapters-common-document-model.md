# ADR-0034: Connector adapters per country, one common document model

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question G1, [ADR-0002](0002-three-programs-modular-inside.md), [ADR-0008](0008-vertical-slices-per-module.md), [ADR-0033](0033-first-events-fat-enough.md), questions G2, G3, G6

## Context

Policy documents come from two fake countries with different source systems (`vision.md`):
- **DE:** blob storage, German, dates as `dd.MM.yyyy`.
- **BG:** a legacy service, Bulgarian, different field names.

Ingestion (chunk, embed, index) must not care where a document came from.

## Options

### Option 1 — One interface, one adapter per country, a common model
- Good: source quirks stop at the adapter (an "anti-corruption layer"). A new country = one new adapter. Each adapter is tested alone.
- Bad: some code per country.

### Option 2 — One generic, config-driven connector
- Good: a new country needs only a mapping file.
- Bad: works only while sources look alike. The mapping language grows into a hidden programming language.

## Decision

We choose **one interface, one adapter per country, and a common document model**.

```csharp
public interface IPolicyDocumentSource
{
    string Country { get; }                       // "DE", "BG"
    IAsyncEnumerable<SourceChange> GetChangesSince(Checkpoint since, CancellationToken ct);
    Task<Stream> OpenContent(string sourceDocumentId, CancellationToken ct);
}

public sealed record PolicyDocument(
    string DocumentId,        // our id, for example "BG-TRAVEL-TERMS-2026"
    string Country,           // "DE" | "BG"
    string Language,          // "de" | "bg"
    string Product,           // "car" | "home" | "travel"
    string Title,
    int Version,
    DateOnly ValidFrom,
    IReadOnlyList<string> AllowedGroups,
    string ContentRef);       // pointer to the content (claim check, ADR-0033)
```

Rules:
1. **Each adapter maps to `PolicyDocument`** and handles its own quirks: field names, date formats, encodings, product codes.
2. **Nothing source-specific leaves an adapter.** Ingestion only sees `PolicyDocument` and `DocumentChanged.v1` (ADR-0033).
3. **Checkpoints** (where each adapter stopped last time) are stored in the Worker database, one row per country.
4. **Mapping errors** (bad date, unknown product) do not stop the run. The document is skipped, logged with the reason, and counted in a metric.
5. **Adapters live as folders** in `PolicyDesk.Documents` (ADR-0010, rule 3): `Connectors/De/`, `Connectors/Bg/`.
6. **Tests per adapter** against a fake source: Azurite (local blob storage emulator) for DE; WireMock.Net (a fake HTTP server) for BG. Each test covers a normal document, a quirky one, and a broken one.

## Consequences

- Good: Ingestion stays simple. Adding Country C is one folder. Strong "anti-corruption layer" story.
- Bad / trade-offs we accept: code per country.
- Follow-up work: G2 (how each adapter detects changes), G3 (where connectors run), G6 (where `AllowedGroups` come from).
