# ADR-0013: On-Behalf-Of / token exchange from MCP server to API

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question E2, [ADR-0011](0011-keycloak-local-entra-id-azure.md), [ADR-0012](0012-mcp-server-validates-tokens-gateway-too.md), questions E3, E4

## Context

The MCP server receives a user token with audience = MCP server (ADR-0012). The MCP spec forbids passing that token to the API. The MCP server needs a **new** token to call the API.

Security ranks second (QA-2). The system of record must know the real user, check the real roles, and audit who did what.

Facts (checked on 2026-12-02):
- **Entra ID:** On-Behalf-Of (OBO) is a standard flow. A **user-assigned** managed identity can act as a federated identity credential on an app registration (GA since May 2025). `Azure.Identity` `OnBehalfOfCredential` accepts a client-assertion callback. Not confirmed in one official page: OBO with a managed-identity credential on a normal app registration.
- **Keycloak:** "standard token exchange" (V2, RFC 8693) is fully supported and on by default in recent 26.x versions. It works between clients in the **same realm**. The requesting client must be **confidential**. Only access tokens can be exchanged.

## Options

### Option 1 — On-Behalf-Of / token exchange
The MCP server swaps the user's token for a new token for the API, still in the user's name.
- Good: the API sees the real user and roles. A bug or prompt injection in the MCP server cannot act as another user.
- Good: in Azure, no secret (managed identity).
- Bad: more setup. One extra call to the IdP per new token (cached).

### Option 2 — App-only token + user id in a header
The MCP server calls the API as itself and sends `X-User-Id`.
- Good: simple.
- Bad: the API must trust the MCP server blindly ("confused deputy"). Any bug can act as any user.

## Decision

We choose **On-Behalf-Of / token exchange**, because the real user's identity must reach the system of record (QA-2).

Rules:
1. **One interface, two implementations** (ADR-0011, rule 4): for example `IApiTokenProvider`. Entra: OBO. Keycloak: standard token exchange.
2. **The new token is for the API only** (audience = API). Scopes are the minimum the tool needs.
3. **Cache tokens** per user and audience until shortly before expiry. Never store refresh tokens.
4. **The MCP server is a confidential client** for the exchange:
   - Locally: a fake, dev-only client secret in the Keycloak realm file.
   - Azure: a user-assigned managed identity as federated credential. Fallback if that fails: a certificate in Key Vault.
5. **Background work with no user** (Notifier, connectors, ingestion) uses an **app-only** identity (client credentials locally, managed identity in Azure). It never pretends to be a user.
6. The API logs the user id from the token with every write (audit).

## Consequences

- Good: real per-user authorization end to end. Strong interview story.
- Bad / trade-offs we accept: more IdP configuration. Two implementations to test.
- Risks to check:
  - Keycloak: does the user token's audience fit the exchange rules (requesting client in the audience)? Add to **spike S2**.
  - Entra: OBO with a managed-identity credential. Check in the first Azure phase. Fallback: certificate in Key Vault.
- Follow-up work: E3 (where roles are checked), E4 (secrets).
