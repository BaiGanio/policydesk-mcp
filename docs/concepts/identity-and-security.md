# Identity and security

## Scenario

An agent needs a sensitive system **on behalf of a user**.

1. **User logs in** to the agent app (OIDC).
2. The app gets a token for the MCP server: **audience = MCP server**, user identity inside.
3. The **gateway** validates the token.
4. The MCP server calls the backend **as the user**:
   - **On-Behalf-Of (OBO) flow:** swap the user token for a token to the backend. The backend sees the real user, so its own permission rules still work.
   - Do **not** use one super-account for everybody. The agent could then see data the user may not see.
5. **Least privilege:** read-only scopes for read tools; a separate role for write tools.
6. **No secrets in code or config.** Services use a **managed identity** (Azure gives the app an identity, no password at all) to read Key Vault and storage.
7. **Network:** backends reachable only from inside (private endpoints / VNet). The gateway is the only public door. (Costs more — a decision.)
8. **Audit:** who called which tool, for which user, when.

## Managed identity in C#

~~~csharp
// Works locally (your az login) and in Azure (managed identity) with the same code
var credential = new DefaultAzureCredential();

builder.Configuration.AddAzureKeyVault(
    new Uri("https://kv-policydesk.vault.azure.net/"), credential);

builder.Services.AddSingleton(_ => new BlobServiceClient(
    new Uri("https://stpolicydocs.blob.core.windows.net/"), credential));
~~~

In Azure: give the identity only the roles it needs, e.g. **Key Vault Secrets User**, **Storage Blob Data Reader**.

## AI-specific risks

- **Prompt injection:** a document or tool result contains *"Ignore previous instructions and …"*. Treat tool output as data. Keep tools least-privilege. Ask a human before risky actions.
- **Data minimization:** return only needed fields. Mask personal data in logs.
- **Output handling:** validate structured output against a schema. Escape output shown in HTML.
- **Cost abuse:** rate limits and budgets per user.
- Reference: **OWASP Top 10 for LLM Applications**.
