# CLAUDE.md — PolicyDesk MCP

## What this repo is

A personal workbench project. It explores how AI agents (and people) connect to business systems through MCP servers, gateways, events and connectors. Fake insurance domain. See `docs/vision.md`.

## Current phase: 1 — implementation

Phase 0 (architecture) is done. Follow `docs/plan.md`. Start with spikes S1 and S2, then Phase 1 (walking skeleton).

Key docs:
- Plan: `docs/plan.md` · Architecture: `README.md` ("Architecture at a glance"), `docs/architecture/overview.md`
- Decisions: `docs/architecture/adr/` (index in its README) · Open items: `docs/architecture/open-questions.md` (I3 still open)
- Guidelines: `docs/guidelines/` (MCP tool design, definition of done) · Interview notes: `docs/interview-notes.md`

## Commands

Not all exist yet; they appear as Phase 1 builds them.
- Build: `dotnet build PolicyDesk.slnx` · Test: `dotnet test PolicyDesk.slnx`
- Run locally: `aspire run` (from `src/PolicyDesk.AppHost`) · Desk app: `ng serve` (in `ui/desk`)
- Azure: `azd up` (or the `deploy` workflow) · teardown with the `teardown` workflow, never `azd down` (ADR-0054). Always tear down after a session.
- Demo prep: `./demo/prepare.sh`

## Who does what

- **The owner writes the code.**
- **Claude** writes, for each issue: the GitHub issue text and a **GitHub Wiki guide** (what to build, every class and interface with its job, code hints or code, diagrams, the 3–5 tests, done-when, commit message). Claude reviews the owner's diffs and answers questions.
- Draft one issue + guide, wait for the owner's review, then continue the same way.

## Workflow per change

1. Work from a GitHub issue (ADR-0048). Branch `<type>/<issue>-<short-name>`.
2. Test-first items (ADR-0045): the failing tests come first, then the code. Bug fixes start with a failing test.
3. **Test budget (ADR-0052): 3–5 obvious tests per task.** Put every other test idea in the milestone's carry-forward issue. Do not choke the work with tests.
4. Tick the definition of done (`docs/guidelines/definition-of-done.md`).
5. Small diffs, small PRs, squash merge (ADR-0046). The owner reviews every diff.

## Owner's standing requests (always)

- **Commit message after every file or code change**, in a code block, Conventional Commits: `type(scope): short summary`, blank line, short "why" body (ADR-0047). One message covers all uncommitted changes.
- **Diagrams wherever they help** (flows, components, sequences, states), as Mermaid. Update the README "Architecture at a glance" and `overview.md` when a component or connection changes.
- **An ADR for every decision** (template `docs/architecture/adr/0000-template.md`, status `Proposed` until the owner accepts). **An interview note** in `docs/interview-notes.md` for every new ADR.
- Decisions: one topic at a time, **at most 2 options**, trade-offs, your recommendation, and the **time cost to the demo**. Then wait.
- Check fast-changing facts (versions, prices, specs, licenses) against current docs before recommending. Say when unsure.

## Never without the owner's explicit OK

Commit, push, merge, tag, create GitHub issues/labels/milestones/releases, change repo settings, deploy to Azure, or create any paid resource.

## Do not touch without asking

- The decision text of an accepted ADR (write a new ADR that amends or supersedes it).
- Committed contract files (OpenAPI, event examples, MCP snapshots) without a reason in the PR.
- Tiers/SKUs in `infra/` (€0 rule).
- Role, scope and group names in the Keycloak realm file and the Entra definitions.

## Always keep

- **Neutrality:** never name a real company, organisation or person in code, docs, commit messages, issues or PRs. Fake names and fake data only.
- **€0 rule (ADR-0016):** the Azure target is €0 per month. Before adding an Azure resource, state tier and price per hour and per month, and offer the free option first. Only Azure OpenAI embeddings are approved as paid (ADR-0038, ADR-0040).
- **No secrets in the repo. Ever.** Managed identity in Azure, user-secrets locally (ADR-0015).
- **Tests prove behavior. Never weaken a test to make it pass.**

## Writing rules

- Simple English: short sentences, active voice, one idea per sentence. Explain a hard word right after it.
- Concrete over vague: real names, real commands, real examples.

## Owner's background

Senior .NET / Angular / Azure / SQL Server developer. Knows OAuth2/OIDC (Keycloak), Docker, Kubernetes (k3s homelab), PostgreSQL + pgvector, and MCP servers. Newer to: Azure API Management, Service Bus in depth, managed identities, CDC.
