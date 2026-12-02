# MCP tool design guideline

Rules for every tool on the PolicyDesk MCP server. Decided in [ADR-0023](../architecture/adr/0023-task-shaped-mcp-tools.md).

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

## 8. Tests

- A `tools/list` snapshot test fails when a name, description, schema or annotation changes by accident.
- Each tool has tests for: a happy path, a bad input (fix hint), not found, and no permission.
