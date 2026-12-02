# MCP tool, resource and prompt design guideline

Rules for every tool, resource and prompt on the PolicyDesk MCP server. Decided in [ADR-0023](../architecture/adr/0023-task-shaped-mcp-tools.md) and [ADR-0024](../architecture/adr/0024-full-mcp-feature-coverage.md).

## 1. One tool = one user task

A tool matches a question a real user asks. It is not a copy of an API endpoint.

| Tool | Kind | User question |
|---|---|---|
| `get_policy` | read | "Show me policy POL-0042." |
| `get_claim_status` | read | "What is the status of claim CLM-2026-000123?" |
| `list_open_claims_for_policy` | read | "List open claims for policy POL-0042." |
| `add_claim_note` | **write** | "Add a note to claim CLM-2026-000123: customer called." |
| `search_policy_terms` | read | "Does the travel policy in Country B cover lost luggage?" |

A new tool needs a row in the permission matrix (ADR-0014) first.

## 2. Names and descriptions

- Name: `verb_noun`, snake_case. Example: `get_claim_status`.
- Description: one or two sentences that say **when** to use the tool and **what it returns**.
- Parameter descriptions give the format and an example.

```
get_claim_status
  "Get the current status of one insurance claim. Use when the user asks about a specific claim id.
   Returns status, last change date and the number of notes."
  claimId: "Claim id, format CLM-YYYY-NNNNNN, for example CLM-2026-000123."
```

## 3. Annotations

Set the spec's hints on every tool:

| Tool kind | `readOnlyHint` | `destructiveHint` | `idempotentHint` |
|---|---|---|---|
| read | `true` | `false` | `true` |
| `add_claim_note` | `false` | `false` | `false` |

Clients use these hints to warn the user or ask for confirmation.

## 4. Output: small and structured

- Return `structuredContent` (with an `outputSchema`) **and** a short text summary.
- Only the fields the model needs. No internal ids, audit fields or full API DTOs.
- Lists: at most **20** items, plus `hasMore: true` and a hint on how to narrow the search.
- Dates in ISO 8601 (`2026-12-02`). Amounts with currency (`"1250.00 EUR"`).

## 5. Input: strict

- Validate formats before calling the API. Example: claim id must match `^CLM-\d{4}-\d{6}$`.
- Reject unknown or extra parameters.

## 6. Errors the model can act on

- Return `isError: true` with a message that says **what is wrong and how to fix it**.
  - Good: "Claim id must look like CLM-2026-000123. You sent 'CLM-123'."
  - Good: "Claim CLM-2026-000999 was not found. Check the id or list the claims for the policy first."
  - Bad: "400 Bad Request", or a stack trace.
- Permission errors keep the protocol error (`403 insufficient_scope`, ADR-0012), so the client can ask for more rights.

## 7. Untrusted text

Claim notes and policy documents are written by people and can contain injected instructions.
- Return such text inside clearly named fields (`noteText`, `excerpt`), never as part of the tool's own instructions.
- Details and more rules: E6 (AI-specific risks).

## 8. Resources

- URI scheme: `policydesk://<kind>/<keys>`. Example: `policydesk://documents/bg/TRAVEL-TERMS-2026`.
- Publish a resource template for each kind. `resources/list` returns only what the user may see.
- Same output rules as tools: small, structured, untrusted text in named fields.
- A new resource kind needs a permission-matrix row first.

## 9. Prompts

- Name: `verb_noun`, like tools. Example: `summarize_claim`.
- A prompt tells the model **which tools to call** and **how to answer**. It never contains data or secrets.
- Arguments have a description with format and example, like tool parameters.

## 10. Tests

- Snapshot tests for `tools/list`, `resources/templates/list` and `prompts/list` fail when a name, description, schema or annotation changes by accident.
- Each tool gets **3–5 tests** (usually: happy path, bad input with fix hint, no permission). Other cases go to the carry-forward issue ([ADR-0052](../architecture/adr/0052-test-budget-and-carry-forward.md)).
