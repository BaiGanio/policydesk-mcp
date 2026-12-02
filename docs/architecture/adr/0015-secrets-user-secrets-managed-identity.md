# ADR-0015: Secrets — user-secrets locally, managed identity in Azure

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question E4, [ADR-0005](0005-local-orchestration-aspire-after-spike.md), [ADR-0011](0011-keycloak-local-entra-id-azure.md), [ADR-0013](0013-on-behalf-of-token-exchange.md), question H4

## Context

Rule from `CLAUDE.md`: no secrets in the repo. Ever.

Our programs need credentials for: SQL Server, the broker, the identity provider (MCP server token exchange, background jobs), storage, and maybe an embedding provider.

The best secret is no secret: Azure managed identities let a program prove who it is without any password.

## Options

### Option 1 — Aspire parameters + user-secrets locally, managed identity in Azure
- Good: no real secret in the repo or in the project folder.
- Good: fits Aspire (ADR-0005). Fewest secrets in Azure.
- Bad: a new machine must run `aspire run` once to create local secrets (automatic).

### Option 2 — `.env` file locally, Key Vault in Azure
- Good: simple, known, works with Compose.
- Bad: a real secret file sits in the project folder. One `git add -f` leaks it. Duplicates what Aspire does.

## Decision

We choose **Aspire parameters + user-secrets locally, and managed identity in Azure**.

Rules:
1. **Locally:**
   - Aspire generates passwords (for example the SQL Server password) and keeps them in .NET user-secrets, outside the repo.
   - Keycloak client secrets in the realm file are **fake, dev-only** values. Their names say so (for example `dev-only-not-a-secret`). They work only on `localhost`.
2. **In Azure:**
   - **Managed identity first** for SQL, Service Bus, Key Vault, storage, and token exchange (ADR-0013).
   - **Key Vault only** for what has no managed identity support (for example an external embedding API key). Programs read it with their managed identity.
3. **No connection string contains a password in Azure.**
4. **Guards:**
   - Secret scanning in CI on every PR (for example gitleaks). A finding fails the build.
   - GitHub push protection is on for the repo.
5. **If spike S1 fails and we use Compose:** a `.env` file is allowed for the visitor demo only, with fake values, and `.env` stays in `.gitignore`.

## Consequences

- Good: almost no secrets exist in Azure at all. Nothing real in the repo.
- Good: interview story: "the best secret is the one you do not have."
- Bad / trade-offs we accept: managed identity does not work locally; local uses generated or fake values. Code must accept both (the Azure SDK's default credential chain handles it).
- Follow-up work:
  - H4: add secret scanning to CI.
  - H3: infrastructure code creates the user-assigned managed identities and role assignments.
