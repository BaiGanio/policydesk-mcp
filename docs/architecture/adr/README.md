# Architecture Decision Records (ADRs)

An ADR is a short file that records **one** important decision: the context, the options, the choice and its consequences.

## Rules

- One decision per file. File name: `NNNN-short-title.md` (e.g. `0002-modular-monolith-with-separate-mcp-server.md`).
- Use [0000-template.md](0000-template.md).
- Status: `Proposed` → `Accepted` or `Rejected`. Later: `Deprecated` or `Superseded by ADR-NNNN`.
- Never edit the decision of an accepted ADR. Write a new ADR that supersedes it.
- Keep it short: one page.

## Index

| # | Title | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-three-programs-modular-inside.md) | Three programs, each a modular monolith inside | Accepted |
| [0003](0003-mcp-server-separate-program.md) | MCP server is a separate program | Accepted |
| [0004](0004-dotnet-11.md) | Use .NET 11 | Accepted |
| [0005](0005-local-orchestration-aspire-after-spike.md) | Local orchestration with Aspire, after a spike | Proposed |
| [0006](0006-sql-server-everywhere.md) | SQL Server everywhere (local and Azure) | Accepted |
| [0007](0007-no-own-ui-for-now.md) | No own UI for now | Superseded by 0053 |
| [0008](0008-vertical-slices-per-module.md) | Vertical slices inside each module | Accepted |
| [0009](0009-light-cqrs-plain-handlers-ef-core.md) | Light CQRS with plain handlers and EF Core | Accepted |
| [0010](0010-one-solution-repo-layout.md) | One solution, repo layout | Accepted |
| [0011](0011-keycloak-local-entra-id-azure.md) | Keycloak locally, Entra ID in Azure | Accepted |
| [0012](0012-mcp-server-validates-tokens-gateway-too.md) | MCP server validates tokens, the gateway checks them too | Accepted |
| [0013](0013-on-behalf-of-token-exchange.md) | On-Behalf-Of / token exchange from MCP server to API | Accepted |
| [0014](0014-roles-checked-in-three-places.md) | Roles checked in three places, the API decides | Accepted |
| [0015](0015-secrets-user-secrets-managed-identity.md) | Secrets: user-secrets locally, managed identity in Azure | Accepted |
| [0016](0016-apim-consumption-zero-cost.md) | APIM Consumption in front of the API only, and the €0 rule | Accepted |
| [0017](0017-own-yarp-gateway.md) | Own YARP gateway, locally and in front of the MCP server | Accepted |
| [0018](0018-apim-policies-xml-in-repo.md) | APIM policies as XML files in the repo | Accepted |
| [0019](0019-azure-container-apps-consumption.md) | Azure Container Apps (Consumption plan) for cloud hosting | Accepted |
| [0020](0020-network-identity-is-the-perimeter.md) | Network — identity is the perimeter | Accepted |
| [0021](0021-official-mcp-sdk-streamable-http-only.md) | Official MCP C# SDK, Streamable HTTP only | Accepted |
| [0022](0022-stateless-mcp-server.md) | Stateless MCP server | Accepted |
| [0023](0023-task-shaped-mcp-tools.md) | Few task-shaped MCP tools, with a design guideline | Accepted |
| [0024](0024-full-mcp-feature-coverage.md) | Show all of MCP — tools, resources, prompts, and a feature map | Accepted |
| [0025](0025-ai-risks-server-enforced-confirmation.md) | AI-specific risks — server-enforced write confirmation | Accepted |
| [0026](0026-minimal-apis-built-in-openapi.md) | Minimal APIs with built-in OpenAPI | Accepted |
| [0027](0027-url-path-versioning.md) | API versioning in the URL path | Accepted |
| [0028](0028-code-first-committed-contracts.md) | Code-first contracts, committed and checked in CI | Accepted |
| [0029](0029-service-bus-basic-queues-only.md) | Azure Service Bus Basic, queues only | Accepted |
| [0030](0030-raw-azure-service-bus-sdk.md) | Raw Azure Service Bus SDK, no messaging framework | Accepted |
| [0031](0031-polling-outbox-relay.md) | Outbox with a polling relay in the API | Accepted |
| [0032](0032-inbox-idempotency-retries-dlq.md) | Idempotent consumers with an inbox, retries, ordering and DLQ replay | Accepted |
| [0033](0033-first-events-fat-enough.md) | First events, "fat enough" payloads | Accepted |
| [0034](0034-connector-adapters-common-document-model.md) | Connector adapters per country, one common document model | Accepted |
| [0035](0035-change-detection-polling-de-cdc-bg.md) | Change detection — polling for DE, CDC on a fake legacy database for BG | Accepted |
| [0036](0036-connectors-as-scheduled-jobs.md) | Connectors as scheduled Container Apps jobs, the rest scales to zero | Accepted |
| [0037](0037-markdown-heading-chunking.md) | Markdown first, chunk by headings with a size cap | Accepted |
| [0038](0038-embeddings-ollama-local-azure-openai.md) | Embeddings — Ollama locally, Azure OpenAI in Azure | Accepted |
| [0039](0039-document-groups-filter-in-sql.md) | Document access: groups copied to the index, filtered in SQL | Accepted |
| [0040](0040-embeddings-large-and-owner-dev-on-azure.md) | Embeddings: text-embedding-3-large in Azure, owner dev uses Azure too | Accepted |
| [0041](0041-bicep-and-azd.md) | Infrastructure as code with Bicep and azd | Accepted |
| [0042](0042-opentelemetry-app-insights-capped.md) | OpenTelemetry everywhere, Application Insights in Azure with a cap | Accepted |
| [0043](0043-resilience-and-idempotency-keys.md) | Resilience: standard handler, idempotency keys on writes | Accepted |
| [0044](0044-definition-of-done.md) | Definition of done as a full checklist in every PR | Accepted |
| [0045](0045-test-first-where-it-pays-off.md) | Test-first where it pays off, test-after for wiring | Accepted |
| [0046](0046-trunk-based-short-branches.md) | Trunk-based development with short branches and squash merge | Accepted |
| [0047](0047-conventional-commits.md) | Conventional Commits | Accepted |
| [0048](0048-github-issues-milestones-board.md) | GitHub Issues, milestones per phase, one project board | Accepted |
| [0049](0049-one-semver-for-the-repo.md) | One SemVer version for the whole repo, releases per milestone | Accepted |
| [0050](0050-github-actions-ci-manual-deploy.md) | GitHub Actions CI, manual deploy with nightly teardown, public repo | Accepted |
| [0051](0051-one-root-claude-md-for-phase-1.md) | One root CLAUDE.md for the implementation phases | Accepted |
| [0052](0052-test-budget-and-carry-forward.md) | Test budget: 3–5 tests per task, the rest in a carry-forward issue | Accepted |
| [0053](0053-angular-desk-app-github-pages.md) | Angular desk app on GitHub Pages | Accepted |
| [0054](0054-teardown-keeps-resource-group.md) | Teardown keeps the resource group, deletes its content | Accepted |
