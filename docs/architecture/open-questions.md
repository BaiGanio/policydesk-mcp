# Open questions

Decisions to make in the architecture brainstorm. Options listed here are **starting points**, not a complete list.
When a question is decided, write `→ ADR-00NN` next to it.

---

## Spikes before Phase 1

A spike is a small, time-limited, throwaway test. It answers one question with facts.

| Id | Question | Time limit | Decides |
|---|---|---|---|
| S1 | Do .NET 11, the MCP C# SDK, Aspire and Testcontainers work together? Can the owner work with Aspire? Does SQL Server 2025 run on the Mac with a vector query? Does `azd` deploy the Aspire app to Container Apps, and how is the Bicep generated? Does the Azure SQL free offer accept `VECTOR`? | 2–3 h | [ADR-0004](adr/0004-dotnet-11.md) fallback, [ADR-0005](adr/0005-local-orchestration-aspire-after-spike.md), [ADR-0006](adr/0006-sql-server-everywhere.md) |
| S2 | Does MCP Inspector log in through Keycloak with PKCE and call one tool on the MCP server, with the token audience checked? How does the MCP C# SDK serve the resource metadata? Does Keycloak token exchange turn that token into an API token? Does the SDK support "input required" (elicitation) in stateless mode? | 2–3 h | [ADR-0012](adr/0012-mcp-server-validates-tokens-gateway-too.md), [ADR-0013](adr/0013-on-behalf-of-token-exchange.md), [ADR-0022](adr/0022-stateless-mcp-server.md) |

---

## A. Style and structure

**A1. Overall style.** Modular monolith, a few services, or full microservices? → [ADR-0002](adr/0002-three-programs-modular-inside.md)
- The topics (gateway, events, connectors) need **some** separate parts. How many is enough to learn, without making it heavy?
- Question: which parts must be separate processes, and which can be modules in one process?

**A2. Code structure inside a service.** Layered / Clean Architecture / vertical slices? → [ADR-0008](adr/0008-vertical-slices-per-module.md)
- Question: how much structure does a small learning project need?

**A3. Repo layout.** One solution with `src/`, `tests/`, `infra/`, `docs/`? Project naming? → [ADR-0010](adr/0010-one-solution-repo-layout.md)

**A4. .NET version.** .NET 10 (LTS, supported until Nov 2028) or .NET 11 (STS, newer features, shorter support)? The local SDK is 11.0.100. → [ADR-0004](adr/0004-dotnet-11.md)

**A5. CQRS.** Split reads and writes into separate models (commands vs queries)? Full CQRS, a light split (separate handlers, one database), or none? A mediator library or plain classes? → [ADR-0009](adr/0009-light-cqrs-plain-handlers-ef-core.md)

## B. MCP server

**B1. Placement.** A separate MCP server that calls the backend API, or an MCP endpoint inside the API? → [ADR-0003](adr/0003-mcp-server-separate-program.md)
**B2. SDK and transport.** Official MCP C# SDK (NuGet `ModelContextProtocol`)? Streamable HTTP for remote use; stdio only for local tests? → [ADR-0021](adr/0021-official-mcp-sdk-streamable-http-only.md)
**B3. Stateless or stateful sessions.** What does the gateway need? What does scaling need? → [ADR-0022](adr/0022-stateless-mcp-server.md)
**B4. Tool design rules.** Granularity, naming, read vs write tools, output size, error format the model can act on. Write them as a short guideline. → [ADR-0023](adr/0023-task-shaped-mcp-tools.md), [guideline](../guidelines/mcp-tool-design.md)
**B5. MCP authorization.** How does the MCP spec's OAuth model fit with the gateway and the identity provider? (Check the current MCP authorization spec.) → [ADR-0012](adr/0012-mcp-server-validates-tokens-gateway-too.md)
**B6. Resources and prompts.** Do we also expose MCP resources (documents) and prompts, or tools only? → [ADR-0024](adr/0024-full-mcp-feature-coverage.md)

## C. Backend API (system of record)

**C1. API style.** Minimal APIs or controllers? OpenAPI generation? → [ADR-0026](adr/0026-minimal-apis-built-in-openapi.md)
**C2. Versioning.** URL (`/v1/`) vs header? How do gateway versions/revisions map to it? Deprecation rules? → [ADR-0027](adr/0027-url-path-versioning.md)
**C3. Data store.** PostgreSQL, SQL Server or SQLite? EF Core or Dapper? → [ADR-0006](adr/0006-sql-server-everywhere.md) (engine), [ADR-0009](adr/0009-light-cqrs-plain-handlers-ef-core.md) (EF Core).
**C4. Contract-first or code-first?** → [ADR-0028](adr/0028-code-first-committed-contracts.md)

## D. Gateway

**D1. Cloud gateway.** Azure API Management — which tier (Consumption, Developer, Basic v2, Standard v2)? Which policies do we need, and does the tier support them? Check prices. → [ADR-0016](adr/0016-apim-consumption-zero-cost.md) (Consumption, €0)
**D2. APIM MCP features.** APIM can expose REST APIs as MCP servers and front existing MCP servers. Use that, or plain HTTP pass-through? (Check current docs and status.) → [ADR-0016](adr/0016-apim-consumption-zero-cost.md) (not in main path; optional on the free AI Gateway preview)
**D3. Local development.** No gateway locally, a simple reverse proxy (e.g. YARP), or the APIM self-hosted gateway in Docker? → [ADR-0017](adr/0017-own-yarp-gateway.md)
**D4. Policy as code.** How do we keep APIM policies in Git and deploy them? → [ADR-0018](adr/0018-apim-policies-xml-in-repo.md)

## E. Identity and security

**E1. Identity provider.** Entra ID only, Keycloak only, or Keycloak locally + Entra ID in Azure? → [ADR-0011](adr/0011-keycloak-local-entra-id-azure.md)
**E2. User delegation.** On-Behalf-Of flow from MCP server to API, or token pass-through, or app-only (client credentials) + user claim? Trade-offs? → [ADR-0013](adr/0013-on-behalf-of-token-exchange.md)
**E3. Roles and scopes.** `Claims.Read`, `Claims.Write` … where are they checked: gateway, MCP server, API, or all? → [ADR-0014](adr/0014-roles-checked-in-three-places.md)
**E4. Secrets.** Managed identity + Key Vault in Azure. Locally: user-secrets, `.env`, or emulators? → [ADR-0015](adr/0015-secrets-user-secrets-managed-identity.md)
**E5. Network.** How far do we go: public endpoints with auth only, or private endpoints / VNet? (Cost!) → [ADR-0020](adr/0020-network-identity-is-the-perimeter.md)
**E6. AI-specific risks.** Prompt injection through tool output, data minimization, audit log, human approval for write tools. → [ADR-0025](adr/0025-ai-risks-server-enforced-confirmation.md)

## F. Events and messaging

**F1. Broker.** Azure Service Bus in cloud. Locally: Service Bus emulator, RabbitMQ, or something else? → [ADR-0029](adr/0029-service-bus-basic-queues-only.md)
**F2. Library.** Raw Azure SDK, Wolverine, MassTransit (check license — v9 is commercial), or Rebus? → [ADR-0030](adr/0030-raw-azure-service-bus-sdk.md)
**F3. Outbox.** Hand-rolled outbox table, or the library's outbox? → [ADR-0031](adr/0031-polling-outbox-relay.md)
**F4. Idempotency, retries, DLQ, ordering.** Which rules and patterns? How do we replay DLQ messages? → [ADR-0032](adr/0032-inbox-idempotency-retries-dlq.md)
**F5. Which events?** First candidates: `ClaimStatusChanged`, `ClaimNoteAdded`, `DocumentChanged`. → [ADR-0033](adr/0033-first-events-fat-enough.md)

## G. Connectors and ingestion

**G1. Connector contract.** One interface + one adapter per country + a canonical document model? → [ADR-0034](adr/0034-connector-adapters-common-document-model.md)
**G2. Change detection.** Polling with "changed since" (ETL), events from the source, or CDC? Which for which source? Idea from F3: make Country B's legacy system a small fake database and read it with CDC. → [ADR-0035](adr/0035-change-detection-polling-de-cdc-bg.md)
**G3. Hosting of connectors and pipeline.** Background services in a worker, Azure Functions, or Container Apps jobs? → [ADR-0036](adr/0036-connectors-as-scheduled-jobs.md)
**G4. Parsing and chunking.** Markdown only first, PDF later? Chunk size and overlap? → [ADR-0037](adr/0037-markdown-heading-chunking.md)
**G5. Embeddings and index.** Ollama locally / Azure OpenAI in cloud? pgvector or Azure AI Search? → Index store: SQL Server vectors, [ADR-0006](adr/0006-sql-server-everywhere.md). Embedding provider: [ADR-0038](adr/0038-embeddings-ollama-local-azure-openai.md), amended by [ADR-0040](adr/0040-embeddings-large-and-owner-dev-on-azure.md).
**G6. Access rights.** How do document permissions travel to the index and get applied at query time? → [ADR-0039](adr/0039-document-groups-filter-in-sql.md)

## H. Hosting, infra, delivery

**H1. Local orchestration.** Docker Compose or Aspire (formerly .NET Aspire) AppHost? → [ADR-0005](adr/0005-local-orchestration-aspire-after-spike.md) (waits for spike S1)
**H2. Cloud hosting.** Azure Container Apps, App Service, AKS, or the k3s homelab for some parts? → [ADR-0019](adr/0019-azure-container-apps-consumption.md)
**H3. Infrastructure as code.** Bicep, Terraform, or `azd`? → [ADR-0041](adr/0041-bicep-and-azd.md)
**H4. CI/CD.** GitHub Actions. Which checks run on every PR? → [ADR-0050](adr/0050-github-actions-ci-manual-deploy.md) (test steps wait for I3)
**H5. Cost guardrails.** Budget alert, teardown script, which resources may stay. → €0 rule in [ADR-0016](adr/0016-apim-consumption-zero-cost.md)

## I. Quality

**I1. Observability.** OpenTelemetry → Aspire dashboard locally, Application Insights in Azure? Correlation id strategy? → [ADR-0042](adr/0042-opentelemetry-app-insights-capped.md)
**I2. Resilience.** `Microsoft.Extensions.Http.Resilience` standard handler? Timeouts, retries, circuit breakers — where? → [ADR-0043](adr/0043-resilience-and-idempotency-keys.md)
**I3. Test strategy.** Unit / integration (Testcontainers) / fake external systems (WireMock.Net) / contract tests (OpenAPI diff, MCP `tools/list` snapshot, Pact?) / end-to-end with an MCP client. → **Later** (owner, 2026-12-02). Decide before the CI setup in Phase 1. Open points:
  - When end-to-end tests run: on every PR, or on `main` + nightly + by hand.
  - ~~Repo public or private~~ → **public**, decided in [ADR-0050](adr/0050-github-actions-ci-manual-deploy.md).
  - Draft layers: unit (xUnit v3); integration (Testcontainers, ASP.NET Core test server); fakes (WireMock.Net, Azurite); contract (OpenAPI drift + oasdiff, event and MCP snapshots with Verify, permission matrix); architecture tests; end-to-end (Aspire testing + MCP client).

**I4. Definition of done** for a feature. → [ADR-0044](adr/0044-definition-of-done.md), [checklist](../guidelines/definition-of-done.md)
**I5. Test-first (TDD) or test-after?** Strict TDD everywhere, or TDD for domain logic and test-after for wiring and infrastructure? → [ADR-0045](adr/0045-test-first-where-it-pays-off.md)

## J. Working style

**J1. Branching and PRs.** Trunk-based with short branches? PR template? → [ADR-0046](adr/0046-trunk-based-short-branches.md)
**J2. Commit style.** Conventional commits? → [ADR-0047](adr/0047-conventional-commits.md)
**J3. Agent rules.** What goes into `CLAUDE.md` for the implementation phases (build/test commands, do-not-touch areas)? → [ADR-0051](adr/0051-one-root-claude-md-for-phase-1.md)
**J4. Issues and tracking.** Every branch starts from a GitHub issue? Branch naming (e.g. `feat/12-claim-note-tool`)? Labels, milestones per phase, a project board? → [ADR-0048](adr/0048-github-issues-milestones-board.md)
**J5. Versions, tags, releases.** SemVer tags (`v0.1.0`) per milestone? GitHub Releases with a changelog? Tag per program or one tag for the repo? → [ADR-0049](adr/0049-one-semver-for-the-repo.md)

## K. User interface

**K1. Do we build our own UI?** Or only use existing tools for the demo (an MCP client, MCP Inspector, the Aspire dashboard, a fake mailbox web page)? If we build one: what for, and when? → [ADR-0007](adr/0007-no-own-ui-for-now.md), superseded by [ADR-0053](adr/0053-angular-desk-app-github-pages.md) (Angular desk app on GitHub Pages)
