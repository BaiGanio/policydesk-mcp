# Definition of done

A feature is **done** only when every item that applies is ticked. Decided in [ADR-0044](../architecture/adr/0044-definition-of-done.md). The PR template (J1) copies this list.

## Checklist

- [ ] **Behaviour** — **3 to 5 tests** prove the main "what" of the issue (usually: happy path, most likely failure, main security rule). Other tests go to the milestone's **carry-forward issue** ([ADR-0052](../architecture/adr/0052-test-budget-and-carry-forward.md)).
- [ ] **Contracts** — OpenAPI, event JSON and MCP list snapshots are updated and committed. No breaking change in an existing version without a new version ([ADR-0028](../architecture/adr/0028-code-first-committed-contracts.md), [ADR-0027](../architecture/adr/0027-url-path-versioning.md)).
- [ ] **Permissions** — the permission matrix is updated for any new route, tool or resource. The matrix test passes ([ADR-0014](../architecture/adr/0014-roles-checked-in-three-places.md)).
- [ ] **Security**
  - [ ] No secrets in code, config or tests ([ADR-0015](../architecture/adr/0015-secrets-user-secrets-managed-identity.md)).
  - [ ] No personal data, note text or tokens in logs ([ADR-0042](../architecture/adr/0042-opentelemetry-app-insights-capped.md)).
  - [ ] Writes use idempotency keys ([ADR-0043](../architecture/adr/0043-resilience-and-idempotency-keys.md)) and, for agent writes, confirmation ([ADR-0025](../architecture/adr/0025-ai-risks-server-enforced-confirmation.md)).
- [ ] **Observability** — the new code shows up in the trace. New failure modes have a metric or a structured log ([ADR-0042](../architecture/adr/0042-opentelemetry-app-insights-capped.md)).
- [ ] **Docs**
  - [ ] An ADR if a decision changed.
  - [ ] The README "Architecture at a glance" diagram if a component or connection changed.
  - [ ] An interview note for each new ADR.
- [ ] **Cost** — no new paid Azure resource without the owner's OK (€0 rule, [ADR-0016](../architecture/adr/0016-apim-consumption-zero-cost.md)).
- [ ] **Review** — a small PR, reviewed by the owner, with a commit message in the agreed style.
- [ ] **Demo** — if the feature is user-visible, the demo script in `demo/` shows it.

## Not applicable?

Write "n/a" and one short reason next to the item. Do not delete items.
