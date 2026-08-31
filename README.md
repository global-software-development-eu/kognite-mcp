<p align="center">
  <img src="assets/icon.png" width="96" alt="Kognite" />
</p>

<h1 align="center">Kognite — agent memory over MCP</h1>

<p align="center">
  Hosted long-term memory for AI agents. Your Claude Code session, your Cursor session,
  and your team's agents all write to and read from the same memory — across sessions,
  across tools.
</p>

<p align="center">
  <a href="https://kognite.dev">Website</a> ·
  <a href="https://kognite.dev/docs/quickstart">Quickstart</a> ·
  <a href="https://kognite.dev/benchmarks">Benchmarks</a> ·
  <a href="https://kognite.dev/changelog">Changelog</a>
</p>

---

> This is the **connection manifest** for the hosted Kognite MCP server.
> The server itself runs at `mcp.kognite.dev` — there is nothing to install or self-host.
> Registry entry: [`dev.kognite/memory`](https://registry.modelcontextprotocol.io/v0/servers?search=kognite) in the official MCP registry.

## Connect in three steps

1. **Get your connection URL** — sign up free at [app.kognite.dev](https://app.kognite.dev) and create an API key. Your URL is `https://mcp.kognite.dev/t/YOUR_KEY` (the token after `/t/` both identifies and authenticates you).
2. **Add it to your agent** (configs below).
3. **Remember something, then recall it** — ask your agent to remember a fact, start a new session, ask it what it knows.

### Claude Code

```bash
claude mcp add --transport http Kognite https://mcp.kognite.dev/t/YOUR_KEY
```

### Cursor / VS Code (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "Kognite": {
      "url": "https://mcp.kognite.dev/t/YOUR_KEY",
      "type": "streamable-http"
    }
  }
}
```

### Any MCP client

Point a `streamable-http` transport at `https://mcp.kognite.dev/t/YOUR_KEY`. Non-MCP agents can use the same operations over the [REST API](https://kognite.dev/docs) with a Bearer key. Official SDKs: [`@kognite/sdk`](https://www.npmjs.com/package/@kognite/sdk) (TypeScript) and [`kognite`](https://pypi.org/project/kognite/) (Python).

## Tools

| Tool | What it does |
| --- | --- |
| `memory_add` | Store a fact, preference, or decision |
| `memory_search` | Semantic + graph-aware recall |
| `memory_get` / `memory_forget` | Fetch or delete a specific memory |
| `episode_log` | Log a conversation snippet — atomic facts are auto-extracted |
| `context_assemble` | Build a ready-to-inject context block for a task |
| `graph_query` | Query the knowledge graph (entities + relationships) |
| `skill_list` / `skill_get` / `skill_run_context` | Reusable skills with memory-backed context |
| `mcp_config_list` / `mcp_config_get` | Per-scope configuration |

## Why Kognite

- **Benchmarked end-to-end, honestly.** LoCoMo through the real ingestion pipeline, answered from the live API, judged by GPT-4o — same judge as Mem0's published numbers, so they're directly comparable. Details: [kognite.dev/benchmarks](https://kognite.dev/benchmarks).
- **A knowledge graph, not a vector dump.** Facts resolve to entities and relationships; recall walks the graph, not just embeddings.
- **Tenant-isolated, permission-scoped keys.** Read-only keys are truly read-only; every surface is scope-filtered.

---

Questions or issues with the hosted server: [kognite.dev](https://kognite.dev) · this repo only tracks the public manifest.
