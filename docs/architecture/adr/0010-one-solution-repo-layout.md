# ADR-0010: One solution, repo layout

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0017](0017-own-yarp-gateway.md) (adds `src/PolicyDesk.Gateway/`), [ADR-0035](0035-change-detection-polling-de-cdc-bg.md) (adds `fakes/` for simulated external systems), [ADR-0053](0053-angular-desk-app-github-pages.md) (adds `ui/desk/`)
- **Related:** open question A3, [ADR-0002](0002-three-programs-modular-inside.md), [ADR-0004](0004-dotnet-11.md), [ADR-0005](0005-local-orchestration-aspire-after-spike.md), [ADR-0008](0008-vertical-slices-per-module.md), questions C4, I3, H3

## Context

We have three programs, several modules, tests, infrastructure code and demo scripts. We need one clear layout and naming scheme.

Priority: time to a working demo, small PRs, easy review.

## Options

### Option 1 — One solution for everything
- Good: one build, one test run, one place for package versions. Fast daily work.
- Good: refactoring across programs is easy.
- Bad: it is easy to couple programs by accident (for example, a shared project reference across a process boundary).

### Option 2 — One solution per program
- Good: closer to separate microservice repos. Each program builds alone.
- Bad: slower daily work. Shared code needs packages or links. Three builds to keep green.

## Decision

We choose **one solution for everything**, because it is the fastest daily loop.

```
policydesk-mcp/
  PolicyDesk.slnx                 one solution (XML format)
  global.json                     pins the SDK (ADR-0004)
  Directory.Build.props           shared settings: nullable, warnings as errors
  Directory.Packages.props        all NuGet versions in one place
  .editorconfig
  src/
    PolicyDesk.AppHost/           Aspire start file (ADR-0005)
    PolicyDesk.ServiceDefaults/   OpenTelemetry, health, resilience
    PolicyDesk.Api/               host: Policy & Claims API
    PolicyDesk.McpServer/         host: MCP server
    PolicyDesk.Worker/            host: worker
    Modules/
      Policies/       PolicyDesk.Policies/  PolicyDesk.Policies.Contracts/
      Claims/         PolicyDesk.Claims/    PolicyDesk.Claims.Contracts/
      Notifications/  PolicyDesk.Notifications/
      Documents/      PolicyDesk.Documents/   (connectors DE/BG, ingestion, search)
  tests/
    PolicyDesk.<Module>.Tests/    one test project per module
    PolicyDesk.ArchitectureTests/
    PolicyDesk.IntegrationTests/  Testcontainers, real SQL Server
  infra/                          cloud setup (tool decided in H3)
  demo/                           prepare.sh, .http files, demo script
  docs/
```

Rules:
1. **Names:** `PolicyDesk.<Part>`. Modules: `PolicyDesk.<Module>` and `PolicyDesk.<Module>.Contracts`.
2. **Central package management:** every NuGet version lives in `Directory.Packages.props`. Projects never set a version.
3. **Connectors start as folders** inside `PolicyDesk.Documents`. They become projects only if the worker is split (ADR-0002).
4. **Contracts across programs:** each consumer owns its copy (see below). A host program never references another host's modules or `*.Contracts`.

## Sharing contracts

There are two kinds of contracts:

| Kind | Example | Risk |
|---|---|---|
| Inside one program (module → module) | Claims → Policies, both in the API | Low: they build and deploy together. |
| Across programs (over the network) | MCP server → API (HTTP); API → Worker (`ClaimNoteAdded`) | High: a mismatch breaks at runtime, not at build time. |

**Inside one program:** modules reference `*.Contracts` as a project reference (ADR-0008).

**Across programs:** we considered two options.
- **Shared code** (project reference to `*.Contracts`): fastest, the compiler finds breaks. But every change forces all consumers to update together. It leads to a "distributed monolith" and makes a later split harder.
- **Each consumer owns its copy, plus contract tests:** chosen.

Rules for cross-program contracts:
1. **The consumer owns its DTOs.** It declares only the fields it needs and ignores unknown fields ("tolerant reader").
   - The MCP server has its own small DTOs (it shapes data for the model anyway, ADR-0003).
   - The Worker has its own copy of each event it consumes.
2. **The producer publishes the contract:** OpenAPI for HTTP, and a JSON example or schema per event.
3. **CI checks the contract:** an OpenAPI diff for HTTP, and snapshot tests of event JSON. A breaking change fails the build. Details in C4 and I3.
4. **Changes are additive only.** Removing or renaming a field needs a new version (`/v2/...`, or a new event type such as `ClaimNoteAdded.v2`).

Why: it is the pattern large organisations use between separately deployed services. Each program can move to its own repo later with no code change. The cost is small: few DTOs, 2–3 events.

## Consequences

- Good: one `dotnet build` and one `dotnet test` for everything.
- Bad / trade-offs we accept: some DTOs exist twice (producer and consumer). Contract tests are needed to catch drift.
- Architecture tests check that no host references another host's modules or `*.Contracts`.
- Follow-up work:
  - Check in spike S1 that `dotnet new sln` on .NET 11 creates `.slnx`.
  - C4 and I3: contract-first or code-first, and contract tests.
