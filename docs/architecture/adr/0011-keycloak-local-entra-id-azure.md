# ADR-0011: Keycloak locally, Entra ID in Azure

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question E1, [ADR-0005](0005-local-orchestration-aspire-after-spike.md), questions B5, E2, E3

## Context

Users log in through an identity provider (IdP). Tokens carry roles such as `Claims.Read` and `Claims.Write`.

Forces:
- The visitor demo must start in under 5 minutes, with no accounts to create (ADR-0005, QA-1).
- Local work and demos should work offline.
- The owner knows Keycloak well. Entra ID, managed identities and On-Behalf-Of are learning goals.

Facts (checked on 2026-12-02): the MCP spec (version 2026-07-28) prefers Client ID Metadata Documents for client registration. Dynamic Client Registration is deprecated. Pre-registration still works. CIMD support in Keycloak and Entra ID is not confirmed.

## Options

### Option 1 — Keycloak locally, Entra ID in Azure
- Good: a realm file gives visitors users and roles with no setup. Works offline. Known tool. Aspire can start it.
- Good: Entra ID, managed identities and On-Behalf-Of are still learned in Azure.
- Bad: two IdPs. Role claims have different shapes. Token exchange differs (Keycloak: standard token exchange, RFC 8693; Entra ID: its own On-Behalf-Of flow). Local tests do not prove the Entra flow.

### Option 2 — Entra ID everywhere
- Good: one IdP. Same tokens everywhere. Real On-Behalf-Of from day one. Free tier covers app registrations and app roles.
- Bad: local work needs internet and a tenant. A visitor needs their own tenant and app registrations, about 15+ minutes. Breaks the 5-minute demo.

## Decision

We choose **Keycloak locally and Entra ID in Azure**, because the visitor demo and offline work matter for the portfolio.

Rules:
1. **Code depends on OIDC standards, not on a vendor.** Each program is configured with an `Authority` and an `Audience`. No vendor SDK in the request path.
2. **Same names in both IdPs.** The Keycloak realm uses the same role names (`Claims.Read`, `Claims.Write`, …), the same audiences and the same client IDs as the Entra app registrations.
3. **Roles are mapped in one place.** A small claims transformation turns Keycloak roles and Entra app roles into the same claims. Handlers never read vendor-specific claims.
4. **Token exchange sits behind one interface.** Two implementations: Keycloak token exchange and Entra On-Behalf-Of. The flow itself is decided in E2.
5. **The realm file lives in the repo** (for example `infra/keycloak/policydesk-realm.json`), with fake users only. No real secrets. Local client secrets are fake and marked as dev-only.

## Consequences

- Good: zero-setup local demo. A good interview story: "the code depends on OIDC, not on one vendor."
- Bad / trade-offs we accept: two sets of IdP config to keep in sync. Two token-exchange implementations.
- Follow-up work:
  - A test checks that the realm file and the Entra setup (from infrastructure code, H3) use the same role names and audiences.
  - Cloud tests must cover the Entra On-Behalf-Of path.
  - B5: how MCP clients register and get tokens.
  - E2: token exchange flow. E3: where roles are checked.
