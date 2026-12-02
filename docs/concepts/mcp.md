# MCP — Model Context Protocol

## What it is

An open standard for connecting AI apps to tools and data.

- A **host** (the AI app, e.g. Claude Code) runs a **client**.
- The client talks to an **MCP server**.
- The server exposes:
  - **tools** — actions the model can call (`get_claim_status`)
  - **resources** — data the app can read (a document, a record)
  - **prompts** — reusable prompt templates
- **Transport:** `stdio` (local process) or **Streamable HTTP** (remote server).
- **Messages:** JSON-RPC. `tools/list` returns tools with JSON schemas. `tools/call` runs one.

## Why MCP instead of direct API calls from the agent

| Direct API calls | MCP server |
|---|---|
| Every agent team writes its own client for every system | Build once, every agent reuses it |
| API shapes are made for programs, not for LLMs | Tools are made for LLMs: clear names, small outputs |
| Hard to govern: who called what? | One place for auth, logs, quotas, versioning |
| Secrets in many places | Secrets only in the server |

## Example tool (official C# SDK, NuGet `ModelContextProtocol`)

~~~csharp
[McpServerToolType]
public sealed class ClaimTools(ClaimsApiClient api)
{
    [McpServerTool(Name = "get_claim_status", ReadOnly = true)]
    [Description("Get the current status of ONE insurance claim. Use when the user gives a claim id.")]
    public async Task<ClaimStatusDto> GetClaimStatus(
        [Description("Claim id, format CLM-YYYY-NNNNNN, e.g. CLM-2026-000123")] string claimId,
        CancellationToken ct)
    {
        if (!ClaimId.TryParse(claimId, out var id))
            throw new McpException("Invalid claim id. Expected format CLM-YYYY-NNNNNN.");

        return await api.GetStatusAsync(id, ct);   // a SMALL DTO, not the full claim
    }
}

// Program.cs
builder.Services.AddMcpServer()
    .WithHttpTransport()
    .WithToolsFromAssembly();
app.MapMcp("/mcp");
~~~

Check the SDK docs for the current API. It changes.

## Tool design rules (first ideas)

- **Names and descriptions are prompts.** Say *when* to use the tool and the exact input format.
- **Small, focused tools.** Not one "do_everything" tool. Not 80 tools either — the model gets confused.
- **Small outputs.** Only the fields the model needs. Saves tokens, avoids data leaks.
- **Errors the model can fix:** "Invalid claim id. Expected format …" — the model can retry correctly.
- **Read vs write.** Write tools need stricter roles, and maybe human approval.
- **Governance:** log every call — user, tool, arguments (masked), result size, time.

## Try it

- **MCP Inspector:** `npx @modelcontextprotocol/inspector` — list and call tools by hand.
- **Claude Code:** `claude mcp add --transport http policydesk http://localhost:5100/mcp`

## Links

- Spec: https://modelcontextprotocol.io
- C# SDK: https://github.com/modelcontextprotocol/csharp-sdk
