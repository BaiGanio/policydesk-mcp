# ADR-0020: Network — identity is the perimeter

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question E5, [ADR-0012](0012-mcp-server-validates-tokens-gateway-too.md), [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0015](0015-secrets-user-secrets-managed-identity.md), [ADR-0016](0016-apim-consumption-zero-cost.md), [ADR-0019](0019-azure-container-apps-consumption.md)

## Context

The €0 rule (ADR-0016) applies. Private networking costs money:
- Private endpoints have a fixed hourly fee each.
- APIM Consumption cannot join a VNet (a private Azure network). That needs a paid tier.

So our endpoints are public. We must decide how to protect them without a network budget.

## Options

### Option 1 — Identity is the perimeter (zero trust)
Trust verified identity, not the network. Turn off every password and key.
- Good: €0. A leaked connection string is useless.
- Bad: the API is reachable without passing APIM.

### Option 2 — VNet + private endpoints
Programs and data services talk over a private network. Only the gateway is public.
- Good: the enterprise standard for production.
- Bad: costs money (private endpoints, a VNet-capable APIM tier). Breaks the €0 rule.

## Decision

We choose **Option 1: identity is the perimeter**.

| Part | Reachable from | Protection |
|---|---|---|
| Gateway (YARP) | Internet | JWT, role per route, rate limit (ADR-0017) |
| MCP server | **Internal ingress only** (only apps in the environment) | JWT (ADR-0012) |
| API, Worker search | Internet (APIM Consumption is outside the environment) | JWT + scope + role in the program itself (ADR-0014, rule 3) |
| Azure SQL | Azure services only (firewall rule) | **Entra authentication only.** SQL logins off. |
| Service Bus, Key Vault, storage | Public endpoint | **Managed identity only.** Access keys and SAS (shared access signatures) off. |

Rules:
1. **No password or key-based auth** on any Azure data service. Infrastructure code turns local auth off.
2. **The API and Worker search keep a basic rate limit** of their own, because a caller can skip APIM.
3. HTTPS only. Container Apps ingress rejects plain HTTP.

**Known gap (documented):** a caller with a valid user token can call the API directly and skip APIM's rate limits and logs. Data stays safe: the API checks token, scope and role itself.

## Consequences

- Good: €0. Strong security without network spend. Good interview story.
- Bad / trade-offs we accept: the APIM bypass gap above. No network isolation.
- **Future option (when budget allows): Option 2.**
  - Container Apps environment in a VNet. Private endpoints for SQL, Service Bus, Key Vault, storage.
  - A VNet-capable APIM tier. The API and Worker get internal ingress only, so APIM can no longer be bypassed.
  - Needs a new ADR with the monthly cost, and the owner's OK (€0 rule).
