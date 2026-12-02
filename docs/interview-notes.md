# Interview notes

One short question and answer per decision. Use them to explain the project in an interview or a demo.
Each entry links to its ADR. Keep answers short: what we chose, why, and the trade-off.

---

## ADR-0002 — Three programs, modular inside

**Q: Why not microservices from the start?**
A: Our topics (gateway, tokens, events) need real process boundaries, but only a few. Three programs give every topic a real network hop. Microservices would add setup and cost that teach nothing new. To keep a later split cheap, each module owns its data and talks only through contracts. Architecture tests check it.

## ADR-0003 — MCP server is a separate program

**Q: Why not put the MCP endpoint inside the API?**
A: A separate MCP server makes the user token cross a real hop, so we can do On-Behalf-Of (swap the user's token for a token for the API). The gateway protects both hops. The system of record stays clean, which matches real life, where you often cannot change the backend. Trade-off: one more program and more latency.

## ADR-0004 — .NET 11

**Q: Why an STS release instead of LTS?**
A: Since 2025, STS releases get 24 months of support. So .NET 11 and .NET 10 end support at about the same time (Nov 2028). We get the newer platform for free. We will move to .NET 12 LTS when it ships.

## ADR-0005 — Aspire, after a spike

**Q: How did you decide on a tool you had never used?**
A: With a time-boxed spike: 2 hours, 4 pass/fail checks. If it fails, we fall back to Docker Compose. The cost of a wrong guess is 2 hours. The demo rules (pre-pull script, Compose export, under 5 minutes) hold either way.

## ADR-0006 — SQL Server everywhere

**Q: Why SQL Server and not PostgreSQL with pgvector?**
A: The Azure SQL free offer means zero database cost in the cloud. SQL Server now has a native `VECTOR` type, and EF Core supports it. We use one engine everywhere, so tests prove what runs in production. We rejected the mix (PostgreSQL locally, SQL Server in Azure). Fallback: move only the Search store to pgvector.

**Q: Why no vector index?**
A: A few hundred chunks. Exact search takes milliseconds and is always correct. An approximate index (DiskANN) helps only at large scale, and it makes permission filters harder. We plan a later experiment with 50,000 chunks.

## ADR-0007 — No own UI

**Q: How do you demo without a UI?**
A: Existing tools cover everything: an MCP chat client, MCP Inspector, the Aspire dashboard, a fake mailbox page and `.http` files. Time goes into the integration topics.

## ADR-0008 — Vertical slices

**Q: Why not Clean Architecture?**
A: Clean Architecture per module means 12+ projects, and one feature touches 3–4 of them. Vertical slices keep one feature in one folder, which gives small diffs. We keep the best part of Clean Architecture: a pure domain with no EF Core or ASP.NET types. Architecture tests guard the rules.

## ADR-0009 — Light CQRS, plain handlers

**Q: Do you use CQRS? Why no MediatR?**
A: Light CQRS: one database, separate command and query handlers. Queries project straight to DTOs with no tracking. Endpoints call handler classes directly, so there is no extra layer and no license to manage. We may try a mediator library after the demo works.

## ADR-0010 — Repo layout and sharing contracts

**Q: How do separately deployed services share contracts?**
A: Three common ways:
1. Shared code (a project or NuGet package). Fast, but every change forces all consumers to update. This leads to a "distributed monolith".
2. A shared schema (OpenAPI, AsyncAPI), with code generated on each side.
3. Each consumer owns its copy and reads only the fields it needs ("tolerant reader"), plus contract tests in CI.

We use 3 across programs and project references only inside one program. Changes are additive. A breaking change needs a new version, for example `ClaimNoteAdded.v2`.

**Q: What breaks if you share a DTO library between services?**
A: Deploy independence. One renamed field means every consumer must rebuild and redeploy at the same time. Without contract tests, the break shows up at runtime.

## ADR-0011 — Keycloak locally, Entra ID in Azure

**Q: Why two identity providers? Isn't that extra work?**
A: Keycloak in a container gives visitors users and roles with zero setup, and it works offline. Entra ID in Azure teaches managed identities and On-Behalf-Of. The code depends on OIDC standards (authority, audience, JWT), not on a vendor. Roles are mapped in one place, and token exchange sits behind one interface. The cost is two small implementations and keeping role names in sync, which a test checks.

## ADR-0012 — MCP auth: the MCP server validates, the gateway too

**Q: How does an MCP client get access to your MCP server?**
A: The MCP server is an OAuth resource server. It publishes Protected Resource Metadata, so the client knows which identity provider to use. The client logs the user in with authorization code + PKCE and asks for a token whose audience is the MCP server. The MCP server validates that token. In Azure, the gateway checks it again.

**Q: Why PKCE and no client secret?**
A: MCP clients run on user machines. They are public clients and cannot keep a secret. PKCE binds each login to a one-time random value, so a stolen login code is useless. Our server-side programs are confidential clients: they use a managed identity in Azure.

**Q: Can the MCP server forward the user's token to the backend API?**
A: No. The MCP spec forbids token passthrough. The MCP server gets a new token for the API (On-Behalf-Of or token exchange). Each token is valid only for one audience.

**Q: What would an enterprise add?**
A: Conditional access (managed devices, MFA), private networking, an allow-list of approved clients, and central security logging. We skipped them because of cost. We know where they plug in.

## ADR-0013 — On-Behalf-Of / token exchange

**Q: How does the backend know which user an AI agent acts for?**
A: The MCP server swaps the user's token for a new token for the API, still in the user's name. Entra ID calls it On-Behalf-Of; Keycloak calls it token exchange (RFC 8693). The API checks the real user's roles and logs the user id.

**Q: Why not call the API as the MCP server and pass the user id in a header?**
A: Then the API must trust the MCP server blindly. That is the "confused deputy" problem: a bug or a prompt injection in the MCP server could act as any user. With token exchange, the identity provider vouches for the user, not our code.

**Q: How do background jobs authenticate?**
A: With an app-only identity (client credentials locally, managed identity in Azure). They never pretend to be a user.

## ADR-0014 — Roles checked in three places

**Q: Where do you check permissions?**
A: In three places. The gateway stops bad calls early. The MCP server returns `insufficient_scope` so the client can ask for more rights. The API is the final judge and also checks data rules. One permission matrix is the source, and a test fails the build if the three drift apart.

**Q: What is the difference between a scope and a role?**
A: A scope is what the client app may do for the user; the user consents to it. A role is what the user may do; an admin assigns it. A call needs both.

## ADR-0015 — Secrets

**Q: How do you handle secrets?**
A: The best secret is the one you do not have. In Azure, every program uses a managed identity for SQL, the broker, storage and token exchange, so there are no passwords. Key Vault holds only what cannot use a managed identity. Locally, Aspire generates passwords into .NET user-secrets, outside the repo. CI scans for secrets, and GitHub push protection blocks known patterns.

## ADR-0015 / ADR-0016 — APIM on a €0 budget

**Q: How did you use API Management without paying for it?**
A: The Consumption tier includes 1M calls per month. It cannot hold long-running SSE connections, so it cannot front the MCP server. It can front the plain REST API behind the MCP server. There it does JWT validation, roles per route, rate limits, quotas, versions and logging. The MCP server validates its own tokens, so that hop is still secure.

**Q: How do you control cloud cost?**
A: A €0 target, free tiers only, a €1 budget alert, and teardown after each session. Any paid resource needs explicit approval with its hourly price.

## ADR-0017 — Own YARP gateway

**Q: Why build your own gateway when you have APIM?**
A: APIM's free tier cannot front the MCP server (no long-running SSE), and there is no APIM locally. A small YARP gateway does the same checks (JWT, role per route, rate limit, correlation id) locally and in front of the MCP server in Azure, at zero cost. One permission matrix drives both gateways, and one test checks that they agree.

## ADR-0018 — APIM policies as code

**Q: How do you manage API gateway configuration?**
A: Policies are XML files in Git, deployed by infrastructure code. The portal is read-only. A test checks each operation's role against the permission matrix. After a teardown, a redeploy gives the same gateway. For many teams and environments I would add APIOps (extract and publish between environments).

## ADR-0019 — Azure Container Apps

**Q: Where does it run in the cloud, and what does it cost?**
A: Azure Container Apps on the Consumption plan. The monthly free grant (180,000 vCPU-seconds, 360,000 GiB-seconds, 2M requests) covers about 50 active hours for our four small apps, and they scale to zero when idle. Images come from a free registry. Managed identity works, which we need for token exchange and passwordless access.

## ADR-0020 — Identity is the perimeter

**Q: How did you secure it without private networking?**
A: Identity is the perimeter. Every Azure data service has passwords and keys turned off; only managed identities and Entra logins work, so a leaked connection string is useless. Every program validates tokens and roles itself. The MCP server has internal ingress only. Known gap: a caller with a valid token can skip APIM's rate limits, so the API keeps its own limit.

**Q: What would you do with a budget?**
A: Put the Container Apps environment in a VNet, add private endpoints for SQL, Service Bus, Key Vault and storage, and use a VNet-capable APIM tier. Then the API is internal only and APIM cannot be bypassed.

## ADR-0021 — MCP SDK and transport

**Q: Why no stdio transport?**
A: stdio has no OAuth; the server takes credentials from the environment. That would be a side door around the gateway, tokens and roles. With Streamable HTTP only, every client takes the same secure path, and what we test is what we run.

## ADR-0022 — Stateless MCP server

**Q: Does your MCP server keep sessions?**
A: No. The MCP spec version 2026-07-28 removed protocol-level sessions: every request is a standalone HTTP POST. If the server needs user input mid-call, it returns "input required" and the client retries with the answer. So any replica can serve any request, which fits scale to zero and gateways without sticky routing.

## ADR-0023 — Task-shaped MCP tools

**Q: How do you design MCP tools?**
A: One tool per real user task, not one per API endpoint. Clear `verb_noun` names, descriptions that say when to use the tool, annotations (read-only, destructive, idempotent), small structured outputs with a cap on list size, strict input validation, and errors that tell the model how to fix the call. A `tools/list` snapshot test catches accidental changes.

**Q: Why not generate tools from OpenAPI?**
A: Generated CRUD tools are low level. The agent needs more steps, makes more mistakes and gets large outputs. Generation is fine for a quick start; task-shaped tools are better for quality.

## ADR-0024 — All of MCP

**Q: What can an MCP server offer besides tools?**
A: Resources (data the client can read or attach, with URI templates) and prompts (ready-made instructions the user picks). We expose policy documents as resources, with the same permission check as search, and two prompts: `summarize_claim` and `check_coverage`.

**Q: What are sampling, elicitation and roots?**
A: They are client features the server can ask for. Sampling: the server asks the client's model to generate text, so the server needs no model of its own; the user should approve it. Elicitation: the server asks the user for input or confirmation mid-call; we use it to confirm writes. Roots: the client tells a local server which folders it may use; not relevant for a remote business server.

**Q: Which MCP features did you not use, and why?**
A: Resource subscriptions, because they need a long-lived stream and our server is stateless; roots, because we are not a file-system server. Completion and sampling are planned as later extras. Every feature is listed in a feature map with the reason.

## ADR-0025 — AI-specific risks

**Q: How do you protect against prompt injection?**
A: We cannot stop an agent from reading bad text, so we limit what it can do. The API checks the real user's rights, so injected text never does more than the user may do. Untrusted text is returned only in named data fields. Every write needs a human "yes" that the server enforces, and all writes are audited.

**Q: How does the server get a human "yes"?**
A: With MCP elicitation: the server asks the user during the call. If the SDK cannot do it, a two-step tool: the first call returns a preview and a single-use code bound to the user, claim and text; the second call with the code writes.

**Q: Why not rely on the client to ask the user?**
A: Tool annotations like `destructiveHint` are hints. Some clients auto-approve. A server-side check cannot be skipped.

## ADR-0026 — Minimal APIs

**Q: Minimal APIs or controllers?**
A: Minimal APIs. Each vertical slice maps its own endpoint, with typed results so the OpenAPI document shows every response, and Problem Details for errors. OpenAPI comes from the built-in `Microsoft.AspNetCore.OpenApi` package and is checked in CI.

## ADR-0027 — API versioning

**Q: How do you version APIs?**
A: Major version in the URL path (`/v1`). A new major version only for breaking changes; additive changes stay. The old version sends `Deprecation` and `Sunset` headers and lives for at least one more release. In APIM, each path version is an APIM version, and non-breaking changes are revisions that we test before making them current.

**Q: What is the difference between an APIM version and a revision?**
A: A version is a separate contract that consumers choose (`/v1`, `/v2`). A revision is a non-breaking change to one version, deployed side by side, tested, and then made current. Consumers do not notice it.

## ADR-0028 — Code-first contracts

**Q: Contract-first or code-first?**
A: Code-first, but the contract is a committed, reviewed artifact. CI fails if the generated OpenAPI differs from the committed file, and a diff tool blocks breaking changes in an existing version. Events have committed JSON examples with snapshot tests on both sides. With many consuming teams I would go contract-first, and use AsyncAPI for events.

## ADR-0029 — Service Bus Basic

**Q: Why Service Bus Basic and not Standard?**
A: Cost (€0 rule) and need. All consumers are in one program, so queues are enough; no fan-out to many programs. Basic still teaches peek-lock, retries, dead-lettering and managed identity. We handle duplicates with an idempotent consumer instead of broker duplicate detection, which is the more portable lesson.

**Q: When would you need topics?**
A: When several independent programs must each get every event. Then each gets its own subscription with its own filters and dead-letter queue.

## ADR-0030 — Raw Service Bus SDK

**Q: Why no messaging framework?**
A: To learn the broker in depth: peek-lock, complete, abandon, dead-letter and delivery count are visible in our code. Our layer is thin: an outbox relay, a consumer host that routes by message type to plain handlers, and clear settlement rules. In a team I would compare it with a library such as Wolverine.

**Q: When do you abandon and when do you dead-letter?**
A: Abandon for temporary errors, so the broker retries until the max delivery count. Dead-letter right away for poison messages that will never succeed: bad JSON, unknown type, failed validation.

## ADR-0031 — Outbox

**Q: What problem does the outbox pattern solve?**
A: Saving data and sending a message are two systems; you cannot commit both atomically. With an outbox, the event is written to a table in the same database transaction as the change. A relay sends it later. No lost events, and no events for rolled-back changes.

**Q: How do you stop two relay instances from sending the same row?**
A: The relay reads with `UPDLOCK, READPAST` in a short transaction. Each instance skips rows another one has locked. A crash after send but before marking can still resend, so delivery is at-least-once and consumers must be idempotent.

**Q: Polling or CDC for the relay?**
A: Polling: simple and testable, about one second of delay. CDC avoids polling but adds setup and delay. CDC fits better for reading changes from a legacy database you do not own.

## ADR-0032 — Idempotent consumers

**Q: How do you get "exactly once" with a message broker?**
A: You do not; you get at-least-once delivery plus an idempotent consumer, which gives "effectively once". We keep an inbox table of processed message ids. For data changes, the inbox row and the change share one transaction. For external side effects like email, we pass the message id as an idempotency key, so a retry after a crash does not send twice.

**Q: How do you handle message order without sessions?**
A: Handlers do not rely on order. Events carry a time and a version, and a handler ignores an event older than the state it already has.

**Q: What happens to a message that keeps failing?**
A: After five deliveries the broker moves it to the dead-letter queue. An operator CLI lists, inspects and replays dead-lettered messages after a fix. Replay keeps the same message id, so the inbox still protects against duplicates.

## ADR-0033 — What goes inside an event (in depth)

**Q: Thin events or fat events? Explain the trade-off.**

There are two main styles:
- **Event notification (thin):** "Claim CLM-2026-000123 got a note." Ids only. Consumers call the producer for details.
- **Event-carried state transfer (fat):** the event carries the data consumers need, so they never call back.

| Concern | Thin (notification) | Fat (state transfer) |
|---|---|---|
| **Runtime coupling** | High. The consumer needs the producer to be up. Producer down → consumer stalls or retries. | Low. The consumer works alone. |
| **Temporal coupling** | Consumer must call soon, while the data still exists. | None. The event is self-contained. |
| **Data freshness** | Consumer reads the latest state. | Consumer sees the state *at the time of the event*. Can be stale. |
| **Load on the producer** | Every event causes a callback. Many consumers → many calls ("thundering herd" after a backlog). | No callbacks. |
| **Security** | Consumer needs credentials and permission to call the producer. Data stays behind the API's access checks. | No extra credentials. But anyone who can read the queue (or the DLQ) sees the data. |
| **Personal data / privacy** | Little or none in messages. Easy to "forget" a person. | Personal data is copied into messages, DLQs, logs and consumer stores. Harder to delete everywhere. |
| **Contract size** | Small and stable. | Every field is a contract. More fields → more versioning work. |
| **Ordering problems** | Less critical: the consumer fetches the current state anyway. | Critical: an old event can overwrite newer data. Needs versions. |
| **Message size** | Tiny. | Can grow. Brokers have size limits (use a reference for large data). |

**What we chose and why:** "fat enough". The event carries only the fields known consumers need. Our Notifier must work when the API is down, and we do not want a Worker → API auth path. We limit the downsides:
- no note text and minimal, fake personal data
- masking in the DLQ tool
- a 7-day message time-to-live
- versions in every event, so old events are ignored
- a reference instead of large content (the "claim check" pattern, for documents)

**When would you choose thin?**
- When data is sensitive and must stay behind the producer's access checks.
- When consumers always need the very latest state.
- When there are many unknown consumers that each need different data.

**When fat?**
- When consumers must keep working while the producer is down.
- When there are many consumers (no callback storm).
- When the consumer builds its own local copy (a read model).

**Hybrid patterns:**
- *Fat enough:* only the fields known consumers need.
- *Claim check:* the event carries a pointer to a large payload in storage.
- *Thin event + public read model:* consumers read from a cache or replica, not the producer's main API.

**Q: What is the "claim check" pattern?**
A: Large data is stored somewhere (blob storage, a table), and the message carries only a reference to it. The consumer fetches the data with the reference. It keeps messages small and below broker limits. We use it for document content.

## ADR-0034 — Connectors and the common model

**Q: How do you integrate several different source systems?**
A: One interface, one adapter per source, and one common model. Each adapter is an anti-corruption layer: field names, date formats and codes from the source stop there. Downstream code only sees the common model. A new source is one new adapter, tested alone against a fake of that source.

**Q: Why not one config-driven connector?**
A: It only works while sources look alike. Blob storage and a legacy service do not. The mapping config slowly turns into a programming language without tests or a debugger.

## ADR-0035 — Change detection and CDC

**Q: How do you detect changes in a source system?**
A: It depends on what the source offers. For blob storage we poll and compare ETags with a checkpoint. For the legacy system, whose API has no change feed, we read its database with CDC: SQL Server records changes in change tables, and we read net changes between two log positions (LSNs). The last LSN is our checkpoint. Push events (for example Event Grid) are a third option when the platform supports them.

**Q: What can go wrong with CDC?**
A: Retention. CDC cleans up old changes. If the connector was down longer than the retention window, its checkpoint LSN no longer exists. We detect that and do a full resync. Also: CDC needs the SQL Server Agent (on-premises/containers), adds a few seconds of delay, and needs read access granted by the system's owner.

## ADR-0036 — Scheduled jobs and scale to zero

**Q: How do you run periodic work on a serverless container platform without paying for idle time?**
A: Not with a timer in an always-on app: min replicas = 1 burns the free grant (memory alone, about 1.3M GiB-seconds per month vs a 360k free grant). We run connectors as scheduled Container Apps jobs that start, work for seconds, and exit. Message consumers scale from zero on queue length, and search scales on HTTP. Same image, two start modes.

## ADR-0037 — Chunking

**Q: How do you chunk documents for RAG?**
A: By structure, not by fixed size. One chunk per section under a heading, split further at paragraph and sentence boundaries if it is too long, with a small overlap. Each chunk carries its heading path, which we embed together with the text and return in results, so answers can cite "Section 4.2". On update we replace all chunks of the old version in one transaction. Golden-file tests check the splitter.

## ADR-0038 — Embeddings

**Q: Which embedding model do you use, and how do you handle different models per environment?**
A: Ollama with `bge-m3` locally and Azure OpenAI `text-embedding-3-small` in Azure, behind one `IEmbeddingGenerator` interface. Both return 1024 dimensions (we request 1024 from Azure OpenAI), so the SQL column is the same. Each environment has its own index; we never mix vectors from different models, and each chunk stores the model that embedded it. Changing models means a full re-index.

**Q: How do you test RAG without a model in CI?**
A: A deterministic fake embedding generator: the same text always gives the same vector. Tests check the pipeline (chunking, storing, filtering, ranking order for known vectors), not the model. A real model runs only locally and in an optional end-to-end job.

## ADR-0039 — Access rights in RAG

**Q: How do you stop RAG from leaking documents a user may not see?**
A: Each document's allowed groups are copied into the index. Search filters by the user's groups from the token **before** ranking, with exact search, so the filter never removes the top results after the fact. Deny by default: no groups means nobody sees it. The same filter guards search and document resources. Tests prove a user without the group gets nothing.

**Q: What is the Entra "groups overage" problem?**
A: If a user is in too many groups, Entra leaves the groups out of the token and adds an overage marker; the app must then call Microsoft Graph. We avoid it by emitting only groups assigned to the application.

**Q: Why filter before ranking?**
A: With an approximate vector index you get the top N first and then filter; if most are forbidden, the user gets few or no results. With exact search and a SQL filter in the same query, ranking only sees allowed chunks.

## ADR-0040 — Same embedding model locally

**Q: Can you run the Azure embedding model locally?**
A: No, it is cloud-only. For the owner's machine, local code calls Azure OpenAI with the developer's own Entra login, so search behaves exactly like the cloud. Visitors use a free local model (Ollama), and tests use a fake. All three sit behind one interface and one vector size (1024).

## ADR-0041 — Bicep and azd

**Q: How do you manage infrastructure?**
A: Bicep, run through azd. Everything is in code, including Entra app registrations (Microsoft Graph Bicep extension). `azd up` creates and deploys; `azd down --purge` removes everything, which keeps the cloud bill at zero between sessions. Aspire generates the starting Bicep for the apps; we own and review it after that.

**Q: Why not Terraform?**
A: We are Azure-only, Bicep needs no state file, and it plugs into Aspire and azd. For multi-cloud I would use Terraform with remote state and locking.

## ADR-0042 — Observability

**Q: How do you trace one request across HTTP and a message broker?**
A: W3C trace context everywhere. HTTP carries `traceparent`; Service Bus messages carry it as a property; the outbox row stores it, so the relay continues the original trace when it sends later. The trace id doubles as the correlation id and is returned in every response.

**Q: How do you keep Application Insights free?**
A: The first 5 GB per month are free. We cap both Application Insights and the Log Analytics workspace (the effective cap is the lower one, and other resources only respect the workspace cap), sample traces, and keep no personal data in logs.

## ADR-0043 — Resilience and idempotency keys

**Q: When is it safe to retry an HTTP call?**
A: Reads are safe. Writes are safe only if they are idempotent. We make every write idempotent with an `Idempotency-Key` header: the API stores the key with the first response and replays it for repeats. Same key with a different body is an error; a duplicate while the first is still running gets 409.

**Q: Where do you put retries?**
A: In the caller, with timeouts, jittered exponential backoff and a circuit breaker (the standard .NET resilience handler). Never in the gateway, to avoid retry storms where each layer multiplies the retries.

**Q: How do HTTP and messaging idempotency fit together?**
A: Idempotency keys protect the HTTP write; the outbox makes the event part of the same transaction; the inbox protects the consumer. Together: no duplicate writes, no lost events, no duplicate side effects.

## ADR-0044 — Definition of done

**Q: How do you make sure architecture rules are followed in daily work?**
A: A definition-of-done checklist in every PR: behaviour tests, contracts, permission matrix, security (secrets, personal data, idempotency, confirmation), observability, docs, cost and demo. Items that do not apply are marked "n/a" with a reason. Automated checks (contract diff, matrix test, secret scan) back the most important items.

## ADR-0045 — TDD with an AI agent

**Q: Do you practise TDD?**
A: Where it pays off: domain rules, mapping, filters, idempotency, validation. There the failing tests come first. Wiring and infrastructure get tests after the code. With an AI agent, the first diff contains only the failing tests; I review that they describe the right behaviour before any code is written. That catches misunderstandings when they are cheapest. Bug fixes always start with a failing test.

## ADR-0046 — Trunk-based development

**Q: What branching model do you use and why?**
A: Trunk-based: one issue, one short-lived branch, one small PR, squash merge into an always-green `main`. Unfinished work stays unwired or behind a flag that is off by default. GitFlow's long-lived branches slow down feedback and cause merge pain; it fits planned releases, not continuous delivery.

## ADR-0047 — Conventional Commits

**Q: How do you write commit messages?**
A: Conventional Commits: `type(scope): summary`, with `!` and a `BREAKING CHANGE:` line for breaking changes, and `Closes #N` to link the issue. With squash merge the PR title becomes the commit, so CI validates the PR title. The history then feeds an automatic changelog.

## ADR-0048 — Issues and planning

**Q: How do you plan and track work?**
A: Every branch starts from a GitHub issue with testable acceptance criteria. Milestones match the phases of the plan, and each ends with a demo and a release tag. A small board shows progress. Spikes are issues too, with a time limit and pass checks.

## ADR-0049 — Versions and releases

**Q: How do you version releases?**
A: One SemVer version for the repo, because all programs ship together. One minor version per milestone, each with a demo, a GitHub Release with notes generated from Conventional Commits, and container images tagged with the version and the commit SHA. Deployments use a version, never `latest`. The API's `/v1` is a separate contract version.

## ADR-0050 — CI/CD

**Q: How does your pipeline deploy to Azure without secrets?**
A: OIDC. GitHub Actions gets a short-lived token from GitHub, and Entra ID trusts it through a federated credential limited to this repo's `main` branch and the deploy workflows. No client secret is stored anywhere. The deploy identity has rights only on one resource group.

**Q: How do you keep cloud costs at zero?**
A: Deploy by hand before a session; teardown by hand after, plus a nightly teardown as a safety net. Only resources with no fixed fee may stay.

## ADR-0051 — Working with an AI agent

**Q: How do you keep an AI coding agent in line?**
A: A short root `CLAUDE.md` with the commands, the workflow (issue → branch → failing tests → code → definition-of-done), what it may never do without approval (commit, push, deploy, change accepted decisions or contracts), and the standing rules (no secrets, fake data only, €0 cloud). Details live in ADRs and guidelines it links to. I review every diff.

## ADR-0052 — Test budget

**Q: How do you balance tests and delivery speed?**
A: A test budget: 3–5 tests per task that prove the main behaviour and the main security rule. Everything else goes into a carry-forward issue per milestone, so it is visible and planned, not forgotten. Cross-cutting automatic checks (contract diff, permission matrix, architecture tests, secret scan) are written once and protect every task.

## ADR-0053 — Desk app for people

**Q: How do people and agents share the same backend safely?**
A: Both go through the same gateway path and the same permission matrix. The desk app logs the user in with PKCE and calls the API directly as the user. The agent goes through the MCP server, which exchanges the user's token for an API token. Either way, the API sees the real user and checks the same roles.

**Q: Where do you keep tokens in a single-page app?**
A: In memory, short-lived, never in localStorage, with a Content-Security-Policy. The enterprise-preferred pattern is a BFF (backend for frontend) that keeps tokens on the server and gives the browser only a cookie. GitHub Pages is static, so we cannot host one; I would use a BFF in production.

## ADR-0054 — Teardown with least privilege

**Q: How do you tear down cloud resources without giving CI broad rights?**
A: The deploy identity only has rights on one resource group, created once by a bootstrap script. Teardown does not delete the group (that would delete the role assignments too); it runs a Complete-mode deployment of an empty template, which removes every resource inside the group, then purges soft-deleted services. It runs by hand and every night.
