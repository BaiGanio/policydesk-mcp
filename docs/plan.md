# Plan — PolicyDesk MCP

- **Status:** Accepted (owner, 2026-12-02)
- **Date:** 2026-12-02
- **Replaces:** [roadmap-draft.md](roadmap-draft.md)
- **Inputs:** [vision](vision.md), [architecture overview](architecture/overview.md), [ADRs](architecture/adr/README.md), [open questions](architecture/open-questions.md)

## 1. How we deliver: local and Azure, back to back

Every phase ships **two counterparts at once**: the feature runs **locally** (Aspire) **and** in **Azure** (the current deploy). We never have a "big Azure phase" at the end.

- **Phase 1 is a walking skeleton.** One thin request goes through **every** layer, locally and in Azure: agent → gateway → MCP server → (APIM in Azure) → API → SQL, with real login, token exchange and one trace. It is thin, but it is complete.
- **Every later phase adds features on both sides.** A phase is done only when its demo works locally **and** in Azure.
- Phases run **one after another** (one owner). Inside a phase, local and cloud work go **side by side**.

Why:
- Azure risks (On-Behalf-Of with managed identity, APIM, scale rules, Entra) show up in Phase 1, not at the end.
- Every milestone is a full, showable demo (QA-1, portfolio).
- Trade-off: Phase 1 is heavier, so the first demo comes later (about 1.5–2 weeks instead of 1).

```mermaid
flowchart LR
  S["Spikes S1, S2<br/>~1 day"] --> P1["v0.1 Walking skeleton<br/>one read tool, all layers<br/>local + Azure"]
  P1 --> P2["v0.2 Read path<br/>all read tools, contracts,<br/>matrix + arch tests"]
  P2 --> PD["v0.3 Desk app<br/>Angular on GitHub Pages,<br/>policies + claims screens"]
  PD --> P3["v0.4 Writes + events<br/>add_claim_note, outbox,<br/>Service Bus, Notifier, DLQ"]
  P3 --> P4["v0.5 Documents + RAG<br/>connectors, CDC, chunking,<br/>embeddings, search, resources"]
  P4 --> P5["v1.0 Polish<br/>API v2 + revision, E2E,<br/>visitor demo"]

  subgraph each["Every phase"]
    L["Local (Aspire)"] --- C["Azure (azd deploy)"]
  end
```

Rough times are for part-time work and are guesses, not promises.

| Phase | Version | Rough time | Demo in one sentence |
|---|---|---|---|
| Spikes | — | ~1 day | Facts for ADR-0004, 0005, 0006, 0012, 0013, 0022, 0041 |
| 1. Walking skeleton | v0.1.0 | 1.5–2 weeks | An agent asks for a claim status; it works locally and in Azure; 401/403/429 at the gateway; one trace. |
| 2. Read path | v0.2.0 | ~1 week | All read tools; contract and permission checks block bad changes. |
| 3. Desk app | v0.3.0 | ~1–1.5 weeks | A clerk logs in on GitHub Pages and browses policies and claims through the same API and permissions as the agent. |
| 4. Writes + events | v0.4.0 | ~1–1.5 weeks | An agent adds a note with a human "yes" (a clerk with a button); the customer gets exactly one email, even with duplicates. |
| 5. Documents + RAG | v0.5.0 | ~1.5–2 weeks | "Does travel cover lost luggage in Country B?" answered with a section reference, only for allowed users. |
| 6. Polish | v1.0.0 | ~0.5–1 week | A visitor runs the demo in under 5 minutes; API v1 and v2 side by side. |

---

## 2. Phases

### Spikes (before Phase 1)

| Spike | Question | Time limit | Pass checks | If it fails |
|---|---|---|---|---|
| **S1** | Do .NET 11, MCP C# SDK 2.x, Aspire, Testcontainers, SQL Server 2025 (Rosetta), Service Bus emulator and `azd` work together? | 2–3 h | `aspire run` starts API + SQL + Service Bus emulator + Keycloak; one trace in the dashboard; `aspire publish` Compose file starts; vector query via EF Core on the Mac; free-offer Azure SQL accepts `VECTOR`; `azd` deploys a hello app to Container Apps; owner can explain the AppHost | New ADRs: Compose (ADR-0005), PostgreSQL for search (ADR-0006), .NET 10 (ADR-0004) |
| **S2** | Does MCP auth work end to end with Keycloak? | 2–3 h | MCP Inspector logs in with PKCE; Protected Resource Metadata + 401 challenge; audience checked; Keycloak token exchange gives an API token; SDK supports "input required" (elicitation) in stateless mode | Audience via mapper (ADR-0012); two-step confirm tool (ADR-0025) |

Each spike is an issue with the Spike template (ADR-0048). Spike code is thrown away.

### Phase 1 — Walking skeleton (v0.1.0)

**What**
- Repo setup: `PolicyDesk.slnx`, `global.json`, `Directory.Build.props`, `Directory.Packages.props`, `.editorconfig` (ADR-0010).
- GitHub setup *(owner action)*: make the repo public, labels, issue and PR templates, milestones, board, branch protection (ADR-0046, 0048, 0050).
- Programs: `AppHost`, `ServiceDefaults`, `Gateway`, `McpServer`, `Api` (Claims module only), empty `Worker`.
- One slice: `GET /v1/claims/{id}` → MCP tool `get_claim_status`. Fake seed data (a few claims).
- Identity: Keycloak realm file locally; Entra app registrations in Azure; PKCE public client; token exchange / On-Behalf-Of (ADR-0011–0013).
- Gateway: YARP locally (both hops) and in Azure (MCP hop); APIM Consumption in Azure (API hop) with `validate-jwt`, role, `rate-limit` (ADR-0016–0018).
- Observability: OpenTelemetry → Aspire dashboard / App Insights with caps (ADR-0042).
- Infra: Bicep + azd: Container Apps env, apps, SQL free offer, identities, App Insights, APIM, Entra, budget €1 (ADR-0041). OIDC for GitHub.
- CI: `pr.yml` (build, PR title, gitleaks, bicep build, CodeQL, the tests that exist); `deploy.yml`, `teardown.yml` with nightly run (ADR-0050).

**Why:** proves the riskiest parts first (identity, gateways, Azure hosting) with the least feature code. QA-1, QA-2, QA-3, QA-5.

**Done when (local and Azure)**
- [ ] MCP Inspector logs in and calls `get_claim_status`; gets status for CLM-2026-000123.
- [ ] No token → 401; user without `Claims.Read` → 403 at the gateway; too many calls → 429.
- [ ] The API sees the real user id (token exchange, not passthrough).
- [ ] One trace from gateway to SQL in the Aspire dashboard **and** App Insights.
- [ ] `azd up` then `azd down --purge` leaves nothing billable; the nightly teardown runs.
- [ ] No secret in the repo or in GitHub; gitleaks passes.

### Phase 2 — Read path (v0.2.0)

**What**
- Policies module; tools `get_policy`, `list_open_claims_for_policy`; full seed (~50 policies, ~200 claims).
- Tool design guideline applied: annotations, `structuredContent`, list caps, fixable errors (ADR-0023).
- Committed contracts: OpenAPI per version, drift check, `oasdiff`; MCP list snapshots (ADR-0026–0028).
- Permission matrix file + matrix test across YARP, APIM XML, MCP tools, API (ADR-0014, 0018).
- Architecture tests (ADR-0008); resilience handler on all clients (ADR-0043, read part).
- MCP extras that need no writes: logging, cancellation (ADR-0024).

**Why:** the full read experience and the guard-rails that protect every later change. QA-2, QA-4.

**Done when (local and Azure)**
- [ ] An agent answers "List open claims for policy POL-0042" correctly.
- [ ] Removing a field from `/v1` fails CI.
- [ ] A route without a matrix entry fails CI.
- [ ] A module referencing another module's internals fails CI.

### Phase 3 — Desk app (v0.3.0)

**What**
- Angular app in `ui/desk/`: login, policies list and detail, claims list and detail with notes (read only) (ADR-0053).
- OIDC + PKCE public client `policydesk-desk-spa` in the Keycloak realm and in Entra (Bicep).
- CORS for `http://localhost:4200` and the GitHub Pages origin in YARP and APIM.
- "Demo backend is offline" banner.
- Workflow: build and publish to GitHub Pages on release tags.

**Why:** people and agents on the same governed API (portfolio story); a classic screen for users who do not chat. QA-1, QA-2.

**Done when (local and Azure)**
- [ ] A clerk logs in and sees policies and claims; a user without `Claims.Read` sees a clear "no access" message (403 from the gateway).
- [ ] The app on GitHub Pages works against the Azure deploy, and shows the offline banner when Azure is down.
- [ ] Tokens are in memory only.

### Phase 4 — Writes and events (v0.4.0)

**What**
- `add_claim_note` with server-enforced confirmation: elicitation, or the two-step fallback (ADR-0025).
- Idempotency keys on writes (ADR-0043); outbox + polling relay (ADR-0031).
- Service Bus: emulator locally, Basic in Azure, queue `claim-events` (ADR-0029, 0030).
- Worker: Notifier with inbox, fake mailbox with idempotency key (ADR-0032, 0033); queue-length scale rule (ADR-0036).
- `policydesk-dlq` CLI (list, show, replay).
- Audit log for writes.
- Desk app: "Add note" button (with idempotency key).

**Why:** the core integration patterns: safe agent writes, outbox, idempotent consumers, DLQ. QA-2, QA-3, QA-4.

**Done when (local and Azure)**
- [ ] A read-only user cannot add a note (403 at the gateway).
- [ ] A note is written only after the user's "yes".
- [ ] The same message delivered twice → one email (test + demo).
- [ ] A retried POST with the same key → one note.
- [ ] A poison message lands in the DLQ; replay after a fix works.
- [ ] One trace spans API → outbox → Service Bus → Notifier.

### Phase 5 — Documents and RAG (v0.5.0)

**What**
- Documents module: `IPolicyDocumentSource`, DE adapter (Azurite / Storage), BG adapter (ADR-0034).
- Fake legacy BG system (`fakes/LegacyBg`) with its own database and CDC; full-resync path (ADR-0035).
- Connector job (Container Apps job, every 15 min; 1 min locally) (ADR-0036); queue `document-events`.
- Ingestion: heading-based chunking (ADR-0037); embeddings with three modes (ADR-0038, 0040); `VECTOR(1024)` exact search (ADR-0006).
- Search endpoint with group filter (ADR-0039); tool `search_policy_terms` with progress.
- MCP resources (policy documents) and prompts (`summarize_claim`, `check_coverage`) (ADR-0024).
- Desk app: document search page (same search endpoint and group filter).

**Why:** connectors, CDC and RAG with access rights. The second big interview topic. QA-1, QA-2.

**Done when (local and Azure)**
- [ ] "Does the travel policy in Country B cover lost luggage?" → answer with a section reference.
- [ ] A user without the document's group gets no chunks and no resources.
- [ ] Changing one BG document updates only its chunks (CDC → event → ingestion).
- [ ] A connector down longer than CDC retention triggers a full resync.
- [ ] Prompts and resources appear in MCP Inspector.

### Phase 6 — Polish (v1.0.0)

**What**
- API `/v2` of one endpoint with a breaking change; `Deprecation`/`Sunset` headers; APIM version + revision demo (ADR-0027).
- End-to-end tests with Aspire testing + an MCP client (I3 decided by then).
- `demo/prepare.sh`, demo script, `.http` files, KQL queries; Compose export with pre-built images for visitors (ADR-0005).
- README demo guide; interview walkthrough from `docs/interview-notes.md`.

**Done when**
- [ ] A visitor with only Docker runs the basic demo in under 5 minutes after pre-pull.
- [ ] All five quality-attribute scenarios (overview §1) can be shown live.
- [ ] Every ADR is Accepted, Rejected or Superseded; open questions closed or "later".

### Later (optional, each needs its own issue; paid items need the owner's OK)

Mediator library comparison (ADR-0009) · DiskANN with 50k chunks (ADR-0006) · Event Grid push for DE (ADR-0035) · Service Bus Standard experiment: topics, duplicate detection, sessions (ADR-0029, paid) · APIM AI Gateway tier preview MCP features (ADR-0016) · MCP completion and sampling (ADR-0024) · `ClaimStatusChanged` + status tool (ADR-0033) · PDF parsing (ADR-0037) · k3s homelab target (ADR-0019) · VNet + private endpoints (ADR-0020, paid) · microservices split (ADR-0002).

---

## 3. Tech list

| Tech | Why | ADR |
|---|---|---|
| .NET 11, C# 15 | Newest platform, same support end as .NET 10 | [0004](architecture/adr/0004-dotnet-11.md) |
| Aspire 13.x | One-command local run, dashboard, Compose export | [0005](architecture/adr/0005-local-orchestration-aspire-after-spike.md) |
| SQL Server 2025 / Azure SQL free offer | One engine for data and vectors; €0 | [0006](architecture/adr/0006-sql-server-everywhere.md) |
| EF Core 10+ | Data access, vector search | [0009](architecture/adr/0009-light-cqrs-plain-handlers-ef-core.md) |
| Minimal APIs + `Microsoft.AspNetCore.OpenApi` | Slices map their own endpoints; built-in OpenAPI | [0026](architecture/adr/0026-minimal-apis-built-in-openapi.md) |
| MCP C# SDK 2.x (Streamable HTTP, stateless) | Official SDK, spec 2026-07-28 | [0021](architecture/adr/0021-official-mcp-sdk-streamable-http-only.md), [0022](architecture/adr/0022-stateless-mcp-server.md) |
| YARP | Own gateway, locally and for the MCP hop | [0017](architecture/adr/0017-own-yarp-gateway.md) |
| Azure API Management (Consumption) | Gateway for the API hop in Azure; €0 | [0016](architecture/adr/0016-apim-consumption-zero-cost.md) |
| Keycloak / Entra ID | Identity locally / in Azure; OIDC only in code | [0011](architecture/adr/0011-keycloak-local-entra-id-azure.md) |
| Azure Service Bus Basic + emulator | Queues, DLQ, peek-lock; €0 | [0029](architecture/adr/0029-service-bus-basic-queues-only.md) |
| `Azure.Messaging.ServiceBus` | Raw SDK, learn the broker | [0030](architecture/adr/0030-raw-azure-service-bus-sdk.md) |
| `Microsoft.Extensions.Http.Resilience` | Timeouts, retries, circuit breakers | [0043](architecture/adr/0043-resilience-and-idempotency-keys.md) |
| OpenTelemetry + Application Insights | One trace end to end; €0 with caps | [0042](architecture/adr/0042-opentelemetry-app-insights-capped.md) |
| Azure OpenAI `text-embedding-3-large` / Ollama `bge-m3` | Embeddings (owner-approved tiny cost) / free for visitors | [0038](architecture/adr/0038-embeddings-ollama-local-azure-openai.md), [0040](architecture/adr/0040-embeddings-large-and-owner-dev-on-azure.md) |
| Microsoft.Extensions.AI (`IEmbeddingGenerator`) | One interface for all embedding modes | [0038](architecture/adr/0038-embeddings-ollama-local-azure-openai.md) |
| Angular (latest stable) + GitHub Pages | Desk app for people; €0 hosting | [0053](architecture/adr/0053-angular-desk-app-github-pages.md) |
| Azure Container Apps (Consumption) + jobs | Hosting, scale to zero; €0 | [0019](architecture/adr/0019-azure-container-apps-consumption.md), [0036](architecture/adr/0036-connectors-as-scheduled-jobs.md) |
| Bicep + Graph extension + azd | Infra incl. Entra as code; up/down | [0041](architecture/adr/0041-bicep-and-azd.md) |
| GitHub Actions + OIDC + GHCR | CI/CD without secrets; free registry | [0050](architecture/adr/0050-github-actions-ci-manual-deploy.md) |
| xUnit v3, Testcontainers, WireMock.Net, Azurite, Verify, oasdiff, an architecture-test library | Tests and contract checks (final split in I3) | [0028](architecture/adr/0028-code-first-committed-contracts.md), I3 |
| gitleaks CLI, CodeQL, Dependabot | Secret scanning, code scanning, updates | [0015](architecture/adr/0015-secrets-user-secrets-managed-identity.md), [0050](architecture/adr/0050-github-actions-ci-manual-deploy.md) |

Exact package versions are pinned in `Directory.Packages.props` at implementation time.

---

## 4. Risks and how we reduce them

| Risk | Impact | Reduce it with |
|---|---|---|
| SQL Server 2025 / Service Bus emulator unstable under Rosetta on the Mac | Slow or broken local loop | Spike S1; fallback: PostgreSQL for search (ADR-0006), Compose |
| Aspire learning curve | Lost time | Spike S1 (2-hour limit); fallback Compose (ADR-0005) |
| Keycloak/Entra audience and `resource` parameter support | MCP login fails | Spike S2; audience mapper / app ID URI (ADR-0012) |
| SDK lacks "input required" in stateless mode | No elicitation | Spike S2; two-step confirm tool (ADR-0025) |
| On-Behalf-Of with a managed-identity credential | Secret needed in Azure | Phase 1 (walking skeleton); fallback certificate in Key Vault (ADR-0013) |
| Service Bus scale rule with managed identity | Connection string needed | Phase 3; fallback Key Vault (ADR-0036) |
| APIM Consumption logging to App Insights | Missing gateway logs | Phase 1 check; YARP logs still there |
| Free grants exceeded (Container Apps, App Insights, SQL) | Unexpected cost | €1 budget alert, caps, nightly teardown, scale to zero |
| Embedding model retirement | Re-index needed | Track the date; one-command re-index (ADR-0038) |
| Phase 1 grows too big | Late first demo | Strict "one thin slice"; anything extra moves to Phase 2 |
| Tokens in the browser (desk app) | Token theft via XSS | In-memory tokens, short lifetimes, CSP meta tag; BFF named as the production alternative (ADR-0053) |

---

## 5. Cost plan (€0 target)

| Resource | Tier | Expected cost | Lives |
|---|---|---|---|
| Container Apps (4 apps + 1 job) | Consumption, scale to zero | €0 (free grant) | Session only |
| Azure SQL (API, Worker, legacy BG) | Free offer, serverless, auto-pause | €0 | Session only |
| APIM | Consumption | €0 (1M calls/month) | Session only |
| Service Bus | Basic | ~€0 | Session only |
| Storage account | Standard LRS | cents at most | Session only |
| App Insights + Log Analytics | Pay-as-you-go, 0.15 GB/day cap | €0 (5 GB free) | Session only |
| Azure OpenAI embeddings | Pay-per-token, no fixed fee | < €0.01/month (**owner-approved**) | May stay |
| Entra ID | Free | €0 | Stays |
| GitHub (Actions, GHCR, CodeQL, Pages) | Free for public repos | €0 | Stays |
| Budget alert | — | — | **€1**, stays |

Teardown: the `teardown` workflow by hand after each session, plus its nightly run. It keeps `rg-policydesk` and its role assignments and deletes everything inside (ADR-0054).

---

## 6. How work flows inside a phase

```mermaid
flowchart LR
  I["Issue<br/>(acceptance criteria)"] --> B["Branch<br/>feat/N-name"]
  B --> T["Failing tests diff<br/>(test-first items)"]
  T --> R1{"Owner<br/>reviews tests"}
  R1 --> C["Code diff"]
  C --> D["DoD checklist<br/>+ commit message"]
  D --> R2{"Owner<br/>reviews PR"}
  R2 --> M["Squash merge<br/>to main"]
  M --> DEP["Deploy to Azure<br/>(by hand) and check"]
```

A phase ends with: all its issues closed, the demo working locally and in Azure, a tag `v0.N.0` and a GitHub Release (ADR-0049).
