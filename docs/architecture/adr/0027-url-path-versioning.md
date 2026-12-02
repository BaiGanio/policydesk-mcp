# ADR-0027: API versioning in the URL path

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question C2, [ADR-0010](0010-one-solution-repo-layout.md) (contract rules), [ADR-0016](0016-apim-consumption-zero-cost.md), [ADR-0018](0018-apim-policies-xml-in-repo.md), [ADR-0026](0026-minimal-apis-built-in-openapi.md), question C4

## Context

The API will change. Consumers (the MCP server, later others) must not break. APIM has "versions" (separate API definitions per version) and "revisions" (safe, non-breaking changes to one version). We want to demo "v1 and v2 side by side".

## Options

### Option 1 — Version in the URL path (`/v1/...`)
- Good: visible in logs, traces, links and `curl`. APIM supports path versions directly. Easy to demo.
- Bad: URLs change between major versions.

### Option 2 — Version in a header (`Api-Version: 2`)
- Good: clean, stable URLs.
- Bad: invisible in logs and links. Harder to demo and test by hand.

## Decision

We choose **the version in the URL path**.

Rules:
1. **Major version only** in the path: `/v1`, `/v2`. No minor versions in URLs.
2. **A new major version only for a breaking change** (removed or renamed field, changed type or meaning, new required input). Additive changes stay in the same version (ADR-0010, contract rule 4).
3. **Deprecation:** the old version returns a `Deprecation` header and a `Sunset` header (the date it goes away), plus a `Link` to the new version. It stays for at least one release.
4. **APIM mapping:** one APIM version per path version. Non-breaking changes to a version are APIM **revisions** (deployed, tested, then made current).
5. **One OpenAPI document per version** (`openapi-v1.json`, `openapi-v2.json`), committed and checked in CI (C4).
6. The MCP server calls one pinned version. Moving it to a new version is its own small PR.

## Consequences

- Good: clear, visible versions. Good demo: v1 and v2 side by side, with deprecation headers.
- Bad / trade-offs we accept: URL changes between major versions.
- Follow-up work:
  - C4: how the OpenAPI files are produced and checked.
  - Demo idea: add a v2 of one endpoint with a breaking change, and show APIM version + revision.
