# ADR-0017: Own YARP gateway, locally and in front of the MCP server

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question D3, [ADR-0002](0002-three-programs-modular-inside.md) (amends: adds a fourth program), [ADR-0010](0010-one-solution-repo-layout.md), [ADR-0012](0012-mcp-server-validates-tokens-gateway-too.md), [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0016](0016-apim-consumption-zero-cost.md), questions D4, H2

## Context

ADR-0014 needs a gateway that checks the role per route. QA-2 promises a `403` **at the gateway**.

- Locally there is no APIM.
- In Azure, APIM Consumption fronts only the MCP server → API hop (ADR-0016). It cannot hold the long SSE connections MCP may use.

So without our own gateway:
- QA-2 is proven only in Azure.
- The visitor demo cannot show the gateway.
- The agent → MCP server hop has no gateway anywhere.

YARP is Microsoft's free, open-source reverse proxy library for .NET. It supports streaming responses such as SSE.

## Options

### Option 1 — Own small gateway program with YARP
- Good: €0. Works offline. Same behaviour locally and in Azure.
- Good: can also front the MCP server (SSE works), locally and in Azure.
- Bad: a fourth program. Its rules repeat APIM's rules for the API hop.

### Option 2 — No local gateway
- Good: no extra program.
- Bad: QA-2 only proven in Azure. No gateway in the visitor demo.

## Decision

We choose **an own gateway program, `PolicyDesk.Gateway`, built with YARP**.

| Where | Agent → MCP server | MCP server → API / Worker search |
|---|---|---|
| Local | PolicyDesk.Gateway | PolicyDesk.Gateway |
| Azure | PolicyDesk.Gateway | APIM Consumption (ADR-0016) |

The gateway does what our APIM policies do:
1. Validate the JWT (issuer, signature, lifetime, audience). Configured with `Authority` and `Audience` (ADR-0011).
2. Check the role per route, read from the permission matrix (ADR-0014). Return `401` / `403`.
3. Rate limit with ASP.NET Core's built-in rate limiter. Per user, from the token's subject. Return `429`.
4. Add a correlation id header if missing, and pass it on.
5. Remove internal headers from responses.
6. Do not buffer streaming responses (SSE for MCP).

Rules:
- The gateway has **no business logic** and **no database**.
- **Amends ADR-0002:** we now have **four** programs. The gateway is infrastructure-like; the other three keep their roles.
- **Amends ADR-0010:** add `src/PolicyDesk.Gateway/`.
- The matrix test (ADR-0014) checks the gateway's routes **and** the APIM policies against the same matrix.

## Consequences

- Good: the visitor demo shows `401` / `403` / `429` locally (QA-1, QA-2).
- Good: the MCP hop has a gateway in Azure too, at €0, if it runs on a free hosting grant (H2).
- Good: interview story: "one permission matrix, two gateway products, one test."
- Bad / trade-offs we accept: a fourth program. Two gateway configs for the API hop in Azure.
- Cost check (€0 rule): in Azure the gateway runs on the hosting picked in H2. It must use a free grant. Container images must come from a free registry (for example GitHub Container Registry), not a paid one.
- Follow-up work:
  - H2: confirm the free hosting grant for four small programs.
  - D4: APIM policies in Git.
  - Pick the YARP version at implementation time (latest stable).
