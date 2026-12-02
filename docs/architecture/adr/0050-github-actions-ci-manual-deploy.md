# ADR-0050: GitHub Actions CI, manual deploy with nightly teardown, public repo

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0054](0054-teardown-keeps-resource-group.md) (teardown keeps the resource group; no `azd down`)
- **Related:** open question H4, [ADR-0015](0015-secrets-user-secrets-managed-identity.md), [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0028](0028-code-first-committed-contracts.md), [ADR-0041](0041-bicep-and-azd.md), [ADR-0046](0046-trunk-based-short-branches.md), [ADR-0047](0047-conventional-commits.md), [ADR-0049](0049-one-semver-for-the-repo.md), question I3

## Context

We need CI (checks on every change) and CD (deploy to Azure). Constraints: no secrets in the repo or in GitHub; the €0 rule; Azure resources exist only during working sessions.

Facts (checked on 2026-12-02):
- GitHub Actions can log in to Azure with **OIDC** (a federated credential): GitHub proves its identity to Entra ID, so no Azure secret is stored in GitHub.
- **CodeQL** code scanning is free for **public** repositories only.
- **Branch protection / rulesets** on the free plan work for **public** repositories only (ADR-0046).
- GitHub Actions minutes are free for public repositories.
- **Gitleaks:** the CLI is MIT-licensed. The official action is free for personal accounts. We run the CLI.

## Options (deploy trigger)

### Option 1 — Deploy by hand, teardown by hand and every night
- Good: resources exist only when needed; the nightly teardown catches forgotten resources.
- Bad: one manual step before a demo.

### Option 2 — Deploy automatically on each release tag
- Good: always up to date.
- Bad: resources exist without a session; still needs teardown.

## Decision

1. **The repo is public** (owner decision, 2026-12-02). Reason: portfolio, free CodeQL, free branch protection, free Actions minutes. The neutrality rule (`CLAUDE.md`) applies to everything: fake data and fake names only.
2. **Deploy by hand, teardown by hand and every night** (Option 1).

**Workflows** (`.github/workflows/`, created in Phase 1):

| Workflow | Trigger | Steps |
|---|---|---|
| `pr.yml` | every PR | PR title check (ADR-0047); build; fast tests (*which ones: I3*); contract drift + `oasdiff` (ADR-0028); gitleaks CLI; `az bicep build` if `infra/` changed; dependency review; CodeQL |
| `main.yml` | push to `main` | same as PR + slower tests (*I3*) |
| `release.yml` | tag `v*` | build and push images to GHCR (version + SHA tags); GitHub Release with generated notes (ADR-0049) |
| `deploy.yml` | manual (`workflow_dispatch`) | `azd up` with OIDC, for a chosen version |
| `teardown.yml` | manual + **nightly (cron)** | `azd down --purge`; keeps only resources with no fixed fee that are allowed to stay (Azure OpenAI, ADR-0040) |

Rules:
1. **Azure login with OIDC only.** The federated credential trusts only this repo's `main` branch and the `deploy`/`teardown` workflows (an Entra app registration with a federated credential, created by Bicep, ADR-0041).
2. **Least privilege** for the deploy identity: Contributor + User Access Administrator on `rg-policydesk` only (needed for role assignments).
3. **Required checks** on `main` (ADR-0046): `pr.yml` must pass.
4. **Pin third-party actions** to a commit SHA. Dependabot updates actions and NuGet packages weekly.
5. **No secrets in workflows.** GitHub environment `azure` holds only non-secret ids (tenant, subscription, client id).
6. Workflow runs that fail on `main` block new merges until fixed.

## Consequences

- Good: €0; no stored cloud secrets; forgotten resources are removed every night.
- Good: interview story: OIDC from CI to the cloud, no secrets.
- Bad / trade-offs we accept: manual deploy before a demo; test steps wait for I3.
- Follow-up work: I3 (test split per workflow); Phase 1 tasks to create workflows, Dependabot config and the OIDC app; make the repo public (owner action).
