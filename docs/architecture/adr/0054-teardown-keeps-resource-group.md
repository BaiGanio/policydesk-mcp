# ADR-0054: Teardown keeps the resource group, deletes its content

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amends:** [ADR-0041](0041-bicep-and-azd.md) (rule 1: `azd down --purge`), [ADR-0050](0050-github-actions-ci-manual-deploy.md) (teardown workflow)
- **Related:** issue #14, [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule)

## Context

The deploy workflow logs in to Azure with OIDC. Its identity has Contributor and User Access Administrator **on `rg-policydesk` only** (ADR-0050, rule 2: least privilege).

`azd down --purge` deletes the whole resource group. The role assignments on that group are deleted with it. The next deploy then has no rights.

## Options

### Option A — Keep the group, delete its content
- Teardown runs a Complete-mode deployment of an empty template on `rg-policydesk`: every resource in the group is deleted, the group and its role assignments stay. Then it purges soft-deleted APIM.
- Good: least privilege stays (rights on one group only).
- Bad: a custom teardown instead of `azd down`; soft-deleted resources must be purged by hand in the workflow.

### Option B — Rights on the subscription
- Good: plain `azd down --purge` works.
- Bad: the deploy identity can change everything in the subscription.

## Decision

The owner chose **Option A**.

Rules:
1. `rg-policydesk` and its role assignments are created **once** by `infra/bootstrap/github-oidc.sh` and never deleted by teardown.
2. Teardown (manual and nightly) = Complete-mode deployment of `infra/empty.json` on `rg-policydesk` + purge of soft-deleted APIM (and other soft-delete resources if added later).
3. `azd down` is **not** used for teardown.
4. Resources allowed to stay (no fixed fee, ADR-0040) live in a **separate** resource group that teardown does not touch.
5. Check once that group-scope role assignments survive a Complete-mode deployment; write the result in issue #14.

## Consequences

- Good: least privilege; nightly safety net still works.
- Bad / trade-offs we accept: own teardown logic to maintain.
