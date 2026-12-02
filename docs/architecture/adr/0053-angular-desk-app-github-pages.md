# ADR-0053: Angular desk app on GitHub Pages

- **Status:** Proposed
- **Date:** 2026-12-02
- **Supersedes:** [ADR-0007](0007-no-own-ui-for-now.md)
- **Related:** open question K1, [ADR-0011](0011-keycloak-local-entra-id-azure.md), [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0017](0017-own-yarp-gateway.md), [ADR-0043](0043-resilience-and-idempotency-keys.md), [ADR-0050](0050-github-actions-ci-manual-deploy.md), [ADR-0052](0052-test-budget-and-carry-forward.md)

## Context

ADR-0007 said: no own UI, an MCP chat app is the UI. The owner now wants a classic screen too:
- People who do not want to chat can see policies, claims and documents.
- Portfolio: "people and agents use the same governed API", built with the owner's Angular skill.

The repo is public (ADR-0050), so **GitHub Pages** hosts static sites for free (€0 rule). GitHub Pages serves static files only: no server code, no custom HTTP headers.

Facts (checked on 2026-12-02): Angular ships a major version about every 6 months; v22 is the latest confirmed in sources (planned June 2026). A newer version may exist.

## Options

### Option 1 — Chat app + MCP Inspector only (ADR-0007)
- Good: zero UI work.
- Bad: no classic screen; no "humans and agents" story.

### Option 2 — Add an Angular "desk" app on GitHub Pages
- Good: €0 hosting; same API and permissions for people and agents; uses the owner's skill.
- Bad: about 1–1.5 weeks; a browser login flow; tokens live in the browser.

## Decision

We choose **an Angular desk app, hosted on GitHub Pages**. The chat app (agents) and MCP Inspector (technical demo) stay.

```mermaid
flowchart LR
  user([Desk clerk]) --> spa["Desk app (Angular)<br/>GitHub Pages"]
  agent["AI chat app"] --> gw["Gateway (YARP)"] --> mcp["MCP server"]
  spa -->|"user token (PKCE)"| apihop["API hop<br/>YARP locally · APIM in Azure"]
  mcp -->|"exchanged token"| apihop
  apihop --> api["Policy & Claims API"]
  apihop --> wrk["Worker search"]
```

Rules:
1. **Angular, latest stable** at implementation time. Folder: `ui/desk/` (amends ADR-0010 layout).
2. **Hosting:** GitHub Pages at `https://<owner>.github.io/policydesk-mcp/`. Deployed by a GitHub Actions workflow on release tags. SPA routing uses a `404.html` copy of `index.html`.
3. **Login:** OIDC authorization code + PKCE (a public client, like ADR-0012). New client `policydesk-desk-spa` in Keycloak and Entra ID, with redirect URIs for `http://localhost:4200` and the GitHub Pages URL. An established OIDC client library for Angular is picked at implementation time.
4. **The desk app calls the API directly as the user** (audience = API). No token exchange: the user is the direct caller. The agent path keeps token exchange (ADR-0013).
5. **Same gateway path and same permissions:** locally through YARP, in Azure through APIM. Same permission matrix (ADR-0014). CORS allows only `http://localhost:4200` and the GitHub Pages origin (APIM `cors` policy, YARP CORS).
6. **Tokens in memory only** (no `localStorage`), short lifetimes. A Content-Security-Policy `<meta>` tag, because GitHub Pages cannot set headers.
7. **Writes from the desk app** (later phases) send an `Idempotency-Key` (ADR-0043). A human click is the confirmation; elicitation is only for agents (ADR-0025).
8. **Backend offline:** Azure runs only during sessions (ADR-0050). When the API is unreachable, the app shows "Demo backend is offline" instead of errors. For local work, `ng serve` points at the local stack.
9. **Tests:** the 3–5 rule (ADR-0052). No browser end-to-end suite at first.

**Grows with the phases** (plan): read screens (policies, claims) → add note → document search.

## Consequences

- Good: €0; a real "humans + agents on one governed API" story; uses Angular.
- Bad / trade-offs we accept: tokens in the browser (no server-side session possible on GitHub Pages); about 1–1.5 weeks of extra work.
- Interview point: the enterprise-preferred pattern for browser apps is a **BFF** (backend for frontend: a small server keeps the tokens, the browser gets only a cookie). We cannot host a BFF on GitHub Pages, so we use PKCE with in-memory tokens and say so.
- Follow-up work: plan update (new phase), README diagram, permission matrix and Bicep for the new client, CORS policies.
