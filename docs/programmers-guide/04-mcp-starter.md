# 04 — McpStarter

**Path:** `D:\McpStarter` · **Type:** MCP server (stdio + Streamable HTTP) ·
**Ports:** HTTP `:5095` (`/mcp`) · **Infra:** none (SQLite)

Use it when AI clients need to **use** your system: Claude Desktop, VS Code/Copilot,
Cursor, or a hosted agent. It exposes a notes knowledge base through the Model Context
Protocol — tools, resources and prompts — over both transports from one codebase.

---

## 1. Solution map

```
src/
  SharedKernel/     Result/Error, Entity, IDateTimeProvider
  Domain/           Note (tag normalisation, limits), NoteErrors
  Application/      Notes/{Search,Get,Create,Recent} — CQRS slices + validators
                    Abstractions: INotesDbContext, messaging, decorators
  Infrastructure/   EF Core 10 + SQLite, InitialCreate migration, seed data,
                    design-time factory, DB path resolution
  Server/           Program.cs (transport switch) + Mcp/{NoteTools,NoteResources,NotePrompts}
tests/              Unit (8) · Architecture (4) · Integration (8, real stdio client)
```

**Dependency flow:** `Server → Infrastructure → Application → Domain → SharedKernel`.

**The rule that matters:** only `Server` references `ModelContextProtocol`. Domain and
Application stay transport-agnostic, so the same use cases can later serve HTTP, gRPC or a
CLI. An architecture test fails the build if the SDK leaks inward.

---

## 2. Transports and request flow

One `Program.cs`, two hosts, chosen by an argument:

| Mode | Entry point | Transport | Who uses it |
|---|---|---|---|
| stdio | `--stdio` | stdin/stdout JSON-RPC | Claude Desktop, VS Code, Cursor, local agents |
| HTTP | default | Streamable HTTP at `/mcp` | hosted servers, remote/multi-client |

```
MCP client
  └─ JSON-RPC  ──►  NoteTools.SearchNotesAsync     ([McpServerTool] auto-discovered)
                       └─ IQueryHandler<SearchNotesQuery, …>
                            └─ EF Core / SQLite
                       ◄── IReadOnlyList<NoteSummary>
  ◄── tool result (JSON)
```

Discovery is convention-based: `AddMcpServer().WithToolsFromAssembly()` scans for
`[McpServerToolType]` classes, so **adding a tool needs no DI registration**.

### The three primitives, all demonstrated

| Kind | Triggered by | Examples here |
|---|---|---|
| **Tools** | the model | `search_notes`, `get_note`, `create_note`, `list_recent_notes`, `list_tags` |
| **Resources** | the client (attached as context) | `notes://recent`, `notes://note/{noteId}` |
| **Prompts** | the human (slash command) | `summarize_note(noteId)` |

---

## 3. Configuration

| Key | Default | Notes |
|---|---|---|
| `ConnectionStrings__Database` | `%LOCALAPPDATA%\McpStarter\notes.db` | absolute on purpose — see §8 gotcha #2 |
| `Urls` | `http://localhost:5095` | HTTP mode only |
| `Logging__LogLevel__Default` | `Information` | always written to **stderr** |
| `--stdio` | — | switches transport |

Client-side configs (`env` values use the double-underscore form).

**Claude Desktop** — `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "notes": {
      "command": "D:\\dotnet\\dotnet.exe",
      "args": ["D:\\McpStarter\\src\\Server\\bin\\Debug\\net10.0\\McpStarter.Server.dll", "--stdio"]
    }
  }
}
```

**VS Code / Copilot** — `.vscode/mcp.json` ships in the repo:

```json
{
  "servers": {
    "notes": {
      "type": "stdio",
      "command": "dotnet",
      "args": ["run", "--project", "${workspaceFolder}/src/Server", "--", "--stdio"]
    }
  }
}
```

---

## 4. Run

```powershell
cd D:\McpStarter

& 'D:\dotnet\dotnet.exe' run --project src/Server -- --stdio   # stdio (for desktop clients)
& 'D:\dotnet\dotnet.exe' run --project src/Server              # HTTP :5095
```

- HTTP root: `GET http://localhost:5095/` (usage text)
- Health: `GET http://localhost:5095/health`
- MCP endpoint: `POST http://localhost:5095/mcp` (Streamable HTTP)

Verify the wire protocol by hand:

```powershell
curl.exe -i -X POST http://localhost:5095/mcp `
  -H "Content-Type: application/json" `
  -H "Accept: application/json, text/event-stream" `
  --data-binary '@init.json'
```

`init.json` = `{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}`

A correct response is `200` + `text/event-stream` + `capabilities: {logging, prompts, resources, tools}`.

The database is created and seeded (three sample notes) on first start.

---

## 5. Extending it

**New tool** — add a method to `NoteTools`, or a new `[McpServerToolType]` class anywhere in
`Server`. No registration step.

```csharp
[McpServerTool(Name = "delete_note", Destructive = true, Idempotent = true)]
[Description("Permanently delete a note. Only use when the user explicitly asks.")]
public async Task<object> DeleteNoteAsync(
    [Description("The note id (GUID).")] string noteId,
    CancellationToken cancellationToken = default)
{
    // delegate to an Application use case
}
```

**New resource** — add to `NoteResources` with a RFC-6570 template (`notes://tag/{tag}`).
**New prompt** — add to `NotePrompts`; return a `ChatMessage`.

### How to write a tool an agent will actually use

1. The method `[Description]` is the **only** thing the model sees before choosing. Write
   it for a reader who cannot see your database, and say *when* to use it.
2. Put `[Description]` on every parameter — it becomes the JSON schema.
3. Set `ReadOnly` / `Destructive` / `Idempotent`; clients show confirmation prompts from them.
4. Return **errors as data** (`new { error = "…" }`) instead of throwing. A model recovers
   from a readable message; a failed JSON-RPC call usually ends the turn.
5. Keep tools thin: parse input → call an Application handler → return a serialisable DTO.

---

## 6. Tests

```powershell
& 'D:\dotnet\dotnet.exe' test        # 20 tests, no Docker, no model, no network
```

- **Unit (8):** creation, tag normalisation, validation, search (title/content/tag/limit/order).
- **Architecture (4):** layer rules + *inner layers must not reference `ModelContextProtocol`*.
- **Integration (8):** the fixture launches `McpStarter.Server --stdio` as a child process and
  drives it with the official `McpClient` — `tools/list`, four tool calls, two resources, one prompt.

> That integration fixture is the template for testing any MCP server: locate the built DLL,
> spawn it with `--stdio`, pass `ConnectionStrings__Database` via `EnvironmentVariables`, and
> assert on `CallToolResult.Content`.

---

## 7. Known limits / next steps

1. **HTTP `/mcp` is unauthenticated.** Add `AddMcp()` authentication (shipped in
   `ModelContextProtocol.AspNetCore`) or front it with your gateway before exposing it.
2. **No update/delete tools** — deliberate; destructive verbs need a product decision.
3. **Search is SQL `LIKE` + in-memory tag filter.** For real corpora use SQLite FTS5, or
   reuse RagStarter's `IDocumentRetriever` — the tool signature does not change.
4. **No pagination** beyond `limit`; **no resource subscriptions** (supported by the SDK, not wired).
5. **stdio is single-client** — one process per client, so a shared DB means concurrent writers
   (SQLite serialises them; fine for light use, not for a team).
6. **No server instructions / custom `serverInfo`** — defaults come from the assembly name.
