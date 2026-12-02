# ADR-0024: Show all of MCP — tools, resources, prompts, and a feature map

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question B6, [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0022](0022-stateless-mcp-server.md), [ADR-0023](0023-task-shaped-mcp-tools.md), questions E6, G6

## Context

MCP servers can offer three things:
- **Tools** — actions the model calls.
- **Resources** — data the client can read and attach (for example a policy document). Resource templates describe families of resources with parameters.
- **Prompts** — ready-made instructions the user picks from a menu.

MCP also has client features (sampling, elicitation, roots) and utilities (completion, logging, progress, cancellation).

The project is also a portfolio. In an interview, the owner must show solid knowledge of **all** of MCP, not only tools.

## Options

### Option 1 — Tools only
- Good: one path, one permission model, fastest to the demo.
- Bad: shows only part of MCP. Weak for the interview goal.

### Option 2 — Tools, resources and prompts, plus a feature map
- Good: shows the full server side of MCP, and explains every other feature.
- Bad: resources need a per-document permission check next to search. About one extra day of work.

## Decision

We choose **Option 2**.

**Resources (read-only):**

| Resource | URI template | Backed by | Permission |
|---|---|---|---|
| Policy document | `policydesk://documents/{country}/{documentId}` | Worker: `GET /v1/documents/{documentId}` | `Documents.Read` + document groups (same check as search, G6) |

- `resources/list` returns only documents the user may see.
- The permission check lives in **one place** in the Worker and is used by both search and documents.

**Prompts (no data, no new permissions):**

| Prompt | Arguments | What it asks the model to do |
|---|---|---|
| `summarize_claim` | `claimId` | Call `get_claim_status`, then summarise status and notes for a clerk. |
| `check_coverage` | `policyId`, `question` | Call `get_policy` and `search_policy_terms`, then answer with quotes from the terms. |

**MCP feature map** — what we use, where, and why not:

| Feature | Use | Where / why |
|---|---|---|
| Tools | **Yes** | ADR-0023 |
| Resources + templates | **Yes** | Policy documents (above) |
| Resource subscriptions | No | Needs a long-lived stream; our server is stateless (ADR-0022). Documents change rarely. |
| Prompts | **Yes** | Two prompts (above) |
| Completion (argument autocomplete) | **Later** | Autocomplete claim and policy ids for prompt arguments. Cheap extra after the demo. |
| Elicitation (ask the user mid-call) | **Yes, if spike S2 passes** | Confirm `add_claim_note` before writing (E6). |
| Sampling (server asks the client's model) | **Later, as an experiment** | For example: summarise a long document with the client's model. Explain the risks in E6. |
| Roots (client shares folders) | No | For local file-system servers. Not relevant for a remote business server. |
| Logging | **Yes** | Log messages on the call's own response (ADR-0022, rule 4). |
| Progress | **Yes** | On `search_policy_terms` (embedding + search can take a moment). |
| Cancellation | **Yes** | `CancellationToken` passed through to the API calls. Free with the SDK. |
| Authorization | **Yes** | ADR-0012, ADR-0013 |

Rules:
1. Resources follow the same output rules as tools (small, structured, untrusted text marked as data).
2. Prompts tell the model **which tools to call**. They never contain data or secrets.
3. The `tools/list` snapshot test also covers `resources/templates/list` and `prompts/list`.
4. A new resource needs a permission-matrix row first (ADR-0014).

## Consequences

- Good: the demo and the docs cover all of MCP. Strong interview position.
- Bad / trade-offs we accept: about one extra day for resources. Prompts cost a few hours.
- Follow-up work:
  - G6: the shared permission check for documents.
  - E6: elicitation for write confirmation; sampling risks.
  - Update the tool design guideline with resource and prompt rules.
