# Roadmap — DRAFT

> **Replaced by [plan.md](plan.md).** Kept for history.
>
> This is a first rough idea, written **before** the architecture brainstorm. It is input for session 01, **not** a decision. The real plan will be `docs/plan.md`.

**Cost rule:** set a budget alert (e.g. €10). Delete cloud resources after each session: `az group delete -n rg-policydesk --yes`.

## Phase 1 — Backend API + MCP server (local)
- Policy & Claims API (OpenAPI), fake seed data.
- MCP server (Streamable HTTP) with tools: `get_policy`, `get_claim_status`, `list_open_claims_for_policy`, `add_claim_note` (write).
- Typed HttpClient + resilience handler. Input validation, small DTOs, fixable errors.
- **Done when:** MCP Inspector and Claude Code can list and call the tools.

## Phase 2 — API Management in front
- Deploy to Azure (e.g. Container Apps). APIM in front.
- Policy: JWT validation, rate limit, correlation id, header cleanup.
- A product with a subscription and a quota. v1 + v2 of one endpoint. A revision.
- Logs to Application Insights.
- **Done when:** no token → 401, wrong role → 403, too many calls → 429; logs show correlation ids.

## Phase 3 — Identity
- Entra ID app registrations and roles (`Claims.Read`, `Claims.Write`).
- On-Behalf-Of from MCP server to API.
- Managed identity + Key Vault. No secrets in the repo.
- **Done when:** a read-only user cannot add a note; no secrets found in the repo.

## Phase 4 — Events
- `ClaimStatusChanged` via outbox → Service Bus topic.
- Idempotent consumer. Poison message → DLQ. Replay tool.
- **Done when:** a duplicate message changes data once (test proves it); DLQ + replay work.

## Phase 5 — Connectors + RAG ingestion
- `IPolicyDocumentSource` with a DE (blob) and a BG (legacy service) adapter.
- Canonical model with allowed groups. Chunk → embed → index. Update and delete handling.
- MCP tool `search_policy_terms(query, country)` with a permission filter.
- **Done when:** changing a document updates only its chunks; users without the group get nothing from it.

## Phase 6 — Tests, observability, CI
- Testcontainers + WireMock.Net. `tools/list` snapshot. OpenAPI diff in CI.
- OpenTelemetry end to end.
- GitHub Actions: build, test, coverage, security scan.
- **Done when:** removing a v1 field fails CI; one request is visible end to end in one trace.
