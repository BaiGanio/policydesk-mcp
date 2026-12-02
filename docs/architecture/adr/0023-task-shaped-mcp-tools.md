# ADR-0023: Few task-shaped MCP tools, with a design guideline

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question B4, [ADR-0003](0003-mcp-server-separate-program.md), [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0016](0016-apim-consumption-zero-cost.md), questions E6, I3

## Context

Tools are how the agent "sees" our system. Bad tools lead to wrong tool choices, extra steps, and large outputs that waste the model's context.

The MCP spec offers tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`), `outputSchema` and `structuredContent`.

## Options

### Option 1 — A few task-shaped tools
Each tool matches a real user question. Small outputs, strict inputs, fixable errors.
- Good: the agent picks the right tool more often. One tool = one permission.
- Bad: hand work for each tool.

### Option 2 — One tool per API endpoint, generated from OpenAPI
- Good: no hand work, always in sync.
- Bad: low-level CRUD tools. More steps, more mistakes, large outputs. (This is what APIM's "REST as MCP" feature produces.)

## Decision

We choose **a few task-shaped tools**, following [docs/guidelines/mcp-tool-design.md](../../guidelines/mcp-tool-design.md).

The first five tools: `get_policy`, `get_claim_status`, `list_open_claims_for_policy`, `add_claim_note` (write), `search_policy_terms`.

Main rules (full text in the guideline):
1. One tool = one user task. A new tool needs a permission-matrix row first.
2. `verb_noun` names; descriptions say when to use the tool.
3. Annotations on every tool.
4. Small `structuredContent` + a short text summary. Lists max 20 items with `hasMore`.
5. Strict input validation.
6. Errors with `isError: true` and a fix hint. No stack traces.
7. Untrusted text in clearly named data fields (E6).
8. `tools/list` snapshot test.

## Consequences

- Good: better agent behaviour, smaller context use, clear permissions.
- Good: interview contrast: "task-shaped tools vs generated CRUD tools".
- Bad / trade-offs we accept: each tool is written by hand.
- Follow-up work: E6 (prompt injection and write confirmation), I3 (snapshot test).
