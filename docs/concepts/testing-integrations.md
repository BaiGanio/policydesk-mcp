# Testing integrations

- **Unit tests:** mapping, validation, adapters with fake data.
- **Integration tests with real dependencies in Docker:** **Testcontainers** (PostgreSQL, SQL Server, Azurite for Azure Storage, Service Bus emulator).
- **Fake external systems:** **WireMock.Net** — recorded responses, and also errors and slow responses. Use them to test timeouts and the circuit breaker.
- **Contract tests:**
  - OpenAPI **breaking-change check** in CI (e.g. `oasdiff`).
  - **Snapshot of MCP `tools/list`** — a changed tool name or schema fails the build on purpose.
  - Consumer-driven contracts with **Pact** — maybe; decide in an ADR.
- **End to end:** MCP Inspector by hand; an automated MCP client test for the main flows.
- **Hard-to-reach systems:** record real responses once (test data), replay in CI; a small smoke test against a real test environment.
- **Rule:** a test must fail when the behavior breaks. Never weaken a test to make it pass.
