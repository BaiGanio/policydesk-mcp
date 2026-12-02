# ADR-0012: MCP server validates tokens, the gateway checks them too

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0016](0016-apim-consumption-zero-cost.md) (rule 6: in Azure, APIM fronts only the MCP server → API hop)
- **Related:** open question B5, [ADR-0003](0003-mcp-server-separate-program.md), [ADR-0011](0011-keycloak-local-entra-id-azure.md), questions D2, D3, E2, E3

## Context

MCP clients (MCP Inspector, chat apps, CLIs) must log the user in and call our MCP server with a token.

MCP spec facts (version 2026-07-28, checked on 2026-12-02):
- The MCP server is an OAuth **resource server**. It **MUST** implement Protected Resource Metadata (RFC 9728) and name its authorization servers.
- It advertises the metadata with a `WWW-Authenticate: Bearer resource_metadata="..."` header on `401`, or at `/.well-known/oauth-protected-resource`.
- Clients **MUST** use PKCE with `S256`. Clients **MUST** send the `resource` parameter (RFC 8707).
- The MCP server **MUST** reject tokens whose audience is not itself.
- **Token passthrough is forbidden.** The MCP server **MUST NOT** forward the client's token to upstream APIs.
- Missing scope: the server **SHOULD** return `403` with `error="insufficient_scope"` and the needed scopes. An invalid or expired token **MUST** get `401`.
- Client registration order: pre-registration, then Client ID Metadata Documents (CIMD), then Dynamic Client Registration (deprecated since 2026-07-28).

Locally there is no Azure API Management (APIM). In Azure, APIM is the gateway.

## Options

### Option 1 — MCP server validates, gateway validates too
- Good: the same code works locally (no gateway) and in Azure (with APIM).
- Good: follows the spec directly. Any MCP client works.
- Good: defence in depth. A call that goes around the gateway still needs a valid token.
- Bad: the token is checked twice in Azure (a few milliseconds).

### Option 2 — Only the gateway handles MCP auth
- Good: no auth code in the MCP server. Strong APIM learning point.
- Bad: no auth locally. Local and cloud behave differently.
- Bad: the MCP server is open if reached around the gateway.

## Decision

We choose **Option 1: the MCP server validates tokens, and the gateway checks them again in Azure**, because it is secure in both places and the code is the same.

Rules:
1. The MCP server serves Protected Resource Metadata and returns `401` with the `resource_metadata` header when the token is missing or invalid.
2. It validates issuer, signature, lifetime and **audience = the MCP server's own URI**. Standard ASP.NET Core JWT validation, configured with `Authority` and `Audience` (ADR-0011, rule 1).
3. Missing scope or role → `403` with `error="insufficient_scope"` and the needed scopes.
4. **No token passthrough.** To call the API, the MCP server gets a new token (flow decided in E2).
5. **Client registration:** one pre-registered **public client**, `policydesk-mcp-client`, in Keycloak and in Entra ID. Authorization code + PKCE (`S256`). No client secret: the client runs on user machines and cannot keep one.
6. The gateway in Azure validates the same token before forwarding (policy details in D1–D4).

## Consequences

- Good: spec-compliant. Works with any MCP client that supports pre-registration.
- Good: interview story: "same flow as an enterprise; two locks, not one."
- Bad / trade-offs we accept: double validation in Azure. Clients without pre-registration support cannot connect until we add CIMD.
- Risks to check:
  - Audience: Keycloak and Entra ID may not fully support the `resource` parameter. We may set the audience with a Keycloak audience mapper and an Entra app ID URI instead.
  - SDK support: check how the MCP C# SDK serves the metadata and the `401` challenge.
- Follow-up work:
  - **Spike S2** (about 2 hours): MCP Inspector logs in through Keycloak with PKCE, calls one tool on the MCP server, and the token audience is checked. Run after S1.
  - Add CIMD when both identity providers support it (new ADR).
  - E2: token exchange flow (MCP server → API). E3: where roles are checked.
