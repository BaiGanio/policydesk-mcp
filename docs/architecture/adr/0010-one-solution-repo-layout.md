# ADR-0010: One solution, repo layout

- **Status:** Proposed
- **Date:** 2026-12-02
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
4. **Contracts across programs:** see "Open point" below. Until it is decided, no host program references another host's modules.

## Open point — sharing contracts across programs

To be decided before this ADR is accepted. See the owner discussion of 2026-12-02.

## Consequences

- Good: one `dotnet build` and one `dotnet test` for everything.
- Bad / trade-offs we accept: we must guard against coupling programs through shared projects (architecture tests, I3).
- Follow-up work:
  - Check in spike S1 that `dotnet new sln` on .NET 11 creates `.slnx`.
  - C4 and I3: contract-first or code-first, and contract tests.
