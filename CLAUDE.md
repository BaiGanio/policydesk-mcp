# CLAUDE.md — PolicyDesk MCP

## What this repo is

A personal workbench project. It explores how AI agents connect to business systems through MCP servers, an API gateway, events and connectors. Fake insurance domain. See `docs/vision.md`.

## Current phase: 0 — architecture brainstorming

**Do not write application code yet.** No projects, no packages, no scaffolding.

The goal of this phase:
1. Agree on quality attributes, architecture style and logical components.
2. Make the decisions in `docs/architecture/open-questions.md`, one by one, and record each as an ADR in `docs/architecture/adr/`.
3. Write `docs/plan.md`: what we build, in which order, with what, and why.

Follow `docs/sessions/01-architecture-brainstorm.md`. Phase 0 ends only when the owner says the plan is accepted.

## How to run the brainstorm

- Take **one topic at a time.** Do not dump all questions at once.
- For each decision: give **at most 2 real options**, the trade-offs that matter, and **your recommendation**. Then wait for the owner.
- Ask "why" questions. Challenge weak choices. This is a discussion, not a form.
- Write the ADR **right after** a decision. Status `Proposed` until the owner accepts, then `Accepted`.
- With each new ADR, add a short question and answer to `docs/interview-notes.md`.
- When an ADR adds, removes or changes a component or a connection, update the "Architecture at a glance" diagram in `README.md` and `docs/architecture/overview.md`.
- Keep `open-questions.md` up to date: link each closed question to its ADR.
- If a decision depends on another one, say so and do the other one first.
- **€0 rule:** the Azure target is €0 per month. Before any decision that adds an Azure resource, state the tier and its price per hour and per month, and offer the free option first. Any paid resource needs the owner's explicit OK. See ADR-0016.
- Check facts that change often (library versions, Azure tiers and prices, MCP spec, SDK APIs) against current docs before you recommend them. Say when you are not sure.

## Writing rules

- Simple English: short sentences, active voice, one idea per sentence. Explain a hard word right after it.
- Concrete over vague: real names, real commands, real examples.
- **Diagrams wherever they help** (flows, components, sequences, states), as Mermaid or plain-text boxes in Markdown.
- ADRs use the template in `docs/architecture/adr/0000-template.md`.

## Neutrality rule

This is a personal project, related to no one. Keep it neutral: **never** name a real company, organisation or person in code, docs, commit messages, issues or PRs. Use fake names and fake data only.

## Commit messages (applies now)

After **every** file or code change, end your reply with a ready-to-use commit message for that change, in a code block.
- The owner commits. You do not commit unless the owner asks.
- Format: Conventional Commits, `type(scope): short summary` (for example `docs(adr): add context diagram`), then a blank line and a short body with the "why" if it helps. See ADR-0047.
- One message covers all changes not yet committed.

## Owner's way of working (for later phases)

- Spec and plan first. Then small steps, small diffs, small PRs.
- The owner reviews every diff.
- Tests prove behavior. Never weaken a test to make it pass.
- Test-first items (ADR-0045): first a diff with only the failing tests, for the owner to review; then the code. Bug fixes start with a failing test.
- **Test budget (ADR-0052): 3–5 obvious tests per task.** Put every other test idea in the milestone's carry-forward issue. Do not choke the work with tests.
- No secrets in the repo. Ever.
- Commit or push only when the owner asks.

## Owner's background

Senior .NET / Angular / Azure / SQL Server developer. Knows OAuth2/OIDC (Keycloak), Docker, Kubernetes (k3s homelab), PostgreSQL + pgvector, and MCP servers. Newer to: Azure API Management, Service Bus in depth, managed identities, CDC.
