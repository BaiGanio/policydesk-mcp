# ADR-0014: Roles checked in three places, the API decides

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question E3, [ADR-0012](0012-mcp-server-validates-tokens-gateway-too.md), [ADR-0013](0013-on-behalf-of-token-exchange.md), questions D1, G6, I3

## Context

A call passes three of our parts: gateway → MCP server → (gateway) → API. We must decide where permissions are checked.

QA-2 promises: "A user with only `Claims.Read` tries to add a note. The gateway rejects the call with `403`." The MCP spec asks the MCP server to answer a missing scope with `403 insufficient_scope`, so the client can ask the user for more rights.

Two words that are easy to mix up:
- **Scope** — what the *client app* may do for the user. The user agrees to it at login. In the token: `scp` (Entra) or `scope`.
- **Role** — what the *user* may do. An admin gives it to the user. In the token: `roles`.

A call is allowed only if the token has **both** the needed scope and the needed role.

## Options

### Option 1 — Three checks, the API is the final judge
- Good: defence in depth. Clear errors. QA-2 holds.
- Bad: three places to keep in sync.

### Option 2 — Only the API checks
- Good: one place, less work.
- Bad: QA-2 fails. The MCP client gets a generic error instead of `insufficient_scope`.

## Decision

We choose **three checks, with the API as the final judge**.

| Place | Checks | On failure |
|---|---|---|
| Gateway | Valid token; role for this route | `401` / `403` |
| MCP server | Scope needed by the tool | `403` with `error="insufficient_scope"` and the scopes |
| API | Scope + role per endpoint; data rules (for example: no notes on a closed claim) | `403`, or `409`/`422` for data rules |

**One permission matrix is the single source.** First draft:

| MCP tool | API route | Scope | Role |
|---|---|---|---|
| `get_policy` | `GET /v1/policies/{id}` | `Policies.Read` | `Policies.Read` |
| `get_claim_status` | `GET /v1/claims/{id}` | `Claims.Read` | `Claims.Read` |
| `list_open_claims_for_policy` | `GET /v1/policies/{id}/claims?status=open` | `Claims.Read` | `Claims.Read` |
| `add_claim_note` | `POST /v1/claims/{id}/notes` | `Claims.Write` | `Claims.Write` |
| `search_policy_terms` | `GET /v1/search/policy-terms` (Worker) | `Documents.Read` | `Documents.Read` + document groups (G6) |

Rules:
1. The matrix lives in one machine-readable file in the repo (format decided in Phase 1). This ADR holds only the first draft.
2. **A test checks** that the gateway policies, the MCP tools and the API endpoints all match the matrix. Drift fails the build.
3. The API never trusts the earlier checks. It checks again.
4. Role and scope names are the same in Keycloak and Entra ID (ADR-0011, rule 2).
5. Document-level access (which documents a user may see) is a data rule, decided in G6.

## Consequences

- Good: a read-only user is stopped at the gateway (QA-2). The MCP client gets an error it can act on.
- Bad / trade-offs we accept: three places to configure. The matrix test keeps them in sync.
- Follow-up work:
  - D1–D4: how the gateway reads the matrix (generated policy or hand-written).
  - Locally there is no APIM (D3). The local gateway must do the role check too, or QA-2 is only proven in Azure.
  - I3: the matrix test.
