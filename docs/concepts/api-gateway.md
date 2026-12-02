# API gateway — Azure API Management (APIM)

## What it is

A "gatekeeper" in front of APIs. Every call goes through it.

- **Gateway** — receives calls, runs **policies**, forwards to the backend.
- **Policies** — XML rules in 4 sections: `inbound`, `backend`, `outbound`, `on-error`. Scopes: global → product → API → operation.
- **Products + subscriptions** — group APIs, give teams keys, set quotas per product.
- **Versions** — `/v1`, `/v2` side by side. **Revisions** — safe, non-breaking changes you test before making them live.
- **Logging** — Application Insights / Log Analytics.
- **Tiers** — Consumption (pay per call, fewer features), Developer (for tests, no SLA), Basic/Standard/Premium and the v2 tiers. Check which policies and features each tier supports, and the price.
- **MCP** — APIM has features to expose REST APIs as MCP servers and to front existing MCP servers. Check the current docs.

## Example policy

~~~xml
<policies>
  <inbound>
    <base />
    <!-- 1. Only valid Entra ID tokens for this API, with the right role -->
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401" require-scheme="Bearer">
      <openid-config url="https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration" />
      <audiences><audience>api://policydesk-mcp</audience></audiences>
      <required-claims>
        <claim name="roles" match="any"><value>Claims.Read</value></claim>
      </required-claims>
    </validate-jwt>
    <!-- 2. Max 60 calls per minute per caller -->
    <rate-limit-by-key calls="60" renewal-period="60"
        counter-key="@(context.Request.Headers.GetValueOrDefault("Authorization","").AsJwt()?.Subject)" />
    <!-- 3. Correlation id for tracing across systems -->
    <set-header name="x-correlation-id" exists-action="skip">
      <value>@(context.RequestId.ToString())</value>
    </set-header>
  </inbound>
  <backend><base /></backend>
  <outbound>
    <base />
    <!-- 4. Don't leak backend details -->
    <set-header name="X-Powered-By" exists-action="delete" />
  </outbound>
  <on-error><base /></on-error>
</policies>
~~~

What it does: blocks bad tokens at the door, limits each user to 60 calls a minute, adds a correlation id to follow one call through all logs.

## API contracts and versioning

1. **Contract first.** Write the OpenAPI spec (or the MCP tool schemas) before code.
2. **Non-breaking** (same version): add an optional field, add an endpoint.
3. **Breaking** (new version): remove/rename a field, change a type, make optional required, change meaning.
4. **Deprecation:** announce, send `Deprecation` and `Sunset` headers, watch who still calls the old version, then remove.
5. **Tolerant reader:** clients ignore fields they don't know.
6. **Contract checks in CI** — see [testing-integrations.md](testing-integrations.md).
