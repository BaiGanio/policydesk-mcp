# ADR-0016: APIM Consumption in front of the API only, and the €0 rule

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open questions D1, D2, H5, [ADR-0012](0012-mcp-server-validates-tokens-gateway-too.md) (amends rule 6), [ADR-0014](0014-roles-checked-in-three-places.md), questions D3, F1, G5

## Context

Azure API Management (APIM) is Azure's managed API gateway. It checks tokens, limits calls, logs calls and manages versions, with XML "policies" and no code changes. Learning it is a project goal.

**Budget: the owner will not pay for a demo project. The Azure target is €0 per month.**

Facts (checked on 2026-12-02 in Microsoft Learn):

| Tier | MCP features | `rate-limit-by-key` | Long-running connections (SSE) | Cost |
|---|---|---|---|---|
| Consumption | No | No | **No** ("not supported in the Consumption tier") | 1M operations/month included |
| Developer (classic) | Yes | Yes | Yes | paid per hour, slow to create |
| Basic v2 | Yes | Yes | Yes | paid per hour, created in minutes |
| AI Gateway tier | Yes | — | — | public preview, free during preview, 2 regions, price not published |

Consumption **does** support `validate-jwt`, `rate-limit` (per subscription), `quota`, versions, revisions, products and subscriptions.

MCP over Streamable HTTP may use SSE (long-running responses). So Consumption cannot safely front the MCP server. The MCP server → API hop is plain REST, so Consumption can front it.

## Options

### Option 1 — €0: Consumption in front of the API only
- Good: €0. Still teaches the main APIM topics: JWT validation, roles per route, rate limits, quotas, versions, revisions, products, logging.
- Good: created in minutes, so it can even stay up between sessions.
- Bad: no APIM in front of the MCP server. No APIM MCP features. No per-user rate limit (per subscription only).

### Option 2 — Small timed costs: Basic v2 for short sessions
- Good: full features, including MCP features and SSE.
- Bad: costs money every session. Breaks the owner's budget.

## Decision

We choose **Option 1**.

| Hop | Gateway in Azure | Cost |
|---|---|---|
| Agent → MCP server | No APIM. The MCP server validates the token itself (ADR-0012, rules 1–3). | €0 |
| MCP server → API | **APIM Consumption**: `validate-jwt`, role per route (ADR-0014), `rate-limit`, `quota`, correlation id, versions | €0 within 1M calls/month |

**Amends ADR-0012, rule 6:** in Azure, the gateway re-validates tokens on the MCP server → API hop only, not on the agent → MCP server hop. The local setup is decided in D3.

**D2 (APIM MCP features):** not in the main path. Optional later experiment on the **AI Gateway tier while it is free in preview**. If it stops being free, we skip it.

### The €0 rule (project-wide)

1. **The Azure target is €0 per month.**
2. Before any decision that adds an Azure resource, Claude states the tier and the **price per hour and per month**, and looks for the free option first.
3. **Any paid resource needs the owner's explicit OK** before it is created.
4. A budget alert at **€1** warns of any spend.
5. Resources that can cost money are deleted after each session (`az group delete -n rg-policydesk --yes`).

## Consequences

- Good: zero cost. APIM is still learned on a real hop.
- Bad / trade-offs we accept: the agent → MCP server hop has no APIM. Rate limits are per subscription, not per user. No APIM MCP features in the main path.
- Follow-up work:
  - D3: local gateway, and whether a small own gateway also fronts the MCP server.
  - F1: Service Bus topics need the Standard tier (base fee). Check the €0 option first.
  - G5: embedding provider; prefer a free option.
  - H5: budget alert at €1.
