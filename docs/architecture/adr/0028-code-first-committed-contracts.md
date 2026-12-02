# ADR-0028: Code-first contracts, committed and checked in CI

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question C4, [ADR-0010](0010-one-solution-repo-layout.md) (contract rules), [ADR-0026](0026-minimal-apis-built-in-openapi.md), [ADR-0027](0027-url-path-versioning.md), questions F5, H4, I3

## Context

Programs talk through contracts: OpenAPI for HTTP, JSON for events. ADR-0010 says consumers own their DTOs and CI checks contracts. We must decide where a contract starts: in code or in a hand-written document.

We have one producing team (us) and few consumers.

## Options

### Option 1 — Code-first, committed contract, breaking-change gate
The code produces the OpenAPI file. The file is committed. CI checks it.
- Good: fast. Contract changes are visible in every PR diff.
- Bad: the design starts in code, not in a shared document.

### Option 2 — Contract-first
Write OpenAPI YAML by hand first, then code or generated stubs.
- Good: consumers agree before code exists. Common when many teams depend on one API.
- Bad: slower. YAML and code must be kept in sync, or generated code must be managed.

## Decision

We choose **code-first, with committed contracts and a breaking-change gate**.

Rules:
1. **HTTP:** the build writes `openapi-v{N}.json` per API version (ADR-0026, ADR-0027). The files are committed next to the host project (for example `src/PolicyDesk.Api/contracts/openapi-v1.json`).
2. **CI check 1 — drift:** CI rebuilds the files. If they differ from the committed ones, the build fails ("commit your contract change").
3. **CI check 2 — breaking changes:** a diff tool (for example `oasdiff`) compares the PR's file with `main`. A breaking change in an existing version fails the build. A breaking change needs a new version (ADR-0027).
4. **Events:** one committed JSON example per event and version (for example `contracts/events/ClaimNoteAdded.v1.json`). A snapshot test serialises the producer's event and compares. The consumer's tests deserialise the same file into the consumer's own copy (ADR-0010).
5. **MCP:** snapshot files of `tools/list`, `resources/templates/list` and `prompts/list` (ADR-0024) are committed contracts too.
6. Contract changes are reviewed like code. A PR that changes a contract file says why.

## Consequences

- Good: fast, and every contract change is visible and gated.
- Good: interview line: "code-first, but the contract is a reviewed, versioned artifact with a breaking-change gate. With many consuming teams I would go contract-first, with AsyncAPI for events."
- Bad / trade-offs we accept: no up-front contract design with consumers.
- Follow-up work: H4 (add both CI checks), I3 (event and MCP snapshot tests), F5 (first events).
