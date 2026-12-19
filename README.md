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
> Registry entry: [`dev.kognite/memory`](https://registry.modelcontextprotocol.io/v0/servers?search=dev.kognite/memory) in the official MCP registry.

## Connect

The server URL is `https://mcp.kognite.dev/mcp`. Your client signs you in through the browser (OAuth) the first time it connects; if you don't have an account yet, you can create a free one there.

To try it without an account, [app.kognite.dev/try](https://app.kognite.dev/try) gives you a key and a ready-made URL that work for 24 hours.

### Claude Code

```bash
claude mcp add --transport http Kognite https://mcp.kognite.dev/mcp
```

Or install the [Claude Code plugin](https://github.com/global-software-development-eu/kognite-claude-plugin), which adds hooks that load your memory when a session starts and save the conversation as you go:

```text
/plugin marketplace add global-software-development-eu/kognite-claude-plugin
/plugin install kognite@kognite
```

### Cursor / VS Code (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "Kognite": {
      "url": "https://mcp.kognite.dev/mcp",
      "type": "streamable-http"
    }
  }
}
```

### Any MCP client

Point a `streamable-http` transport at `https://mcp.kognite.dev/mcp`. A client that can't sign in with OAuth can use `https://mcp.kognite.dev/t/YOUR_API_KEY` instead, with a key from [app.kognite.dev/api-keys](https://app.kognite.dev/api-keys). A client that only speaks stdio can run `npx kognite mcp` ([`kognite` on npm](https://www.npmjs.com/package/kognite)).

Agents that don't speak MCP can use the same operations over the [REST API](https://kognite.dev/docs/rest-api) with a Bearer key. SDKs: [`@kognite/sdk`](https://www.npmjs.com/package/@kognite/sdk) (TypeScript) and [`kognite`](https://pypi.org/project/kognite/) (Python).

## Tools

| Tool | What it does |
| --- | --- |
| `memory_add` | Store a fact, preference or decision |
| `memory_search` | Hybrid semantic, full-text and graph recall |
| `memory_get` / `memory_forget` | Fetch or delete a specific memory |
| `memory_history` | What a memory replaced, and what replaced it |
| `memory_review` | Approve or reject facts waiting for review |
| `memory_share` | Copy or move a memory into a team |
| `episode_log` | Log a conversation; atomic facts are extracted from it |
| `context_assemble` | A token-budgeted context bundle for a task |
| `context_blocks_list` / `context_block_set` | Pinned standing instructions (conventions, stack, setup) |
| `graph_query` | Query the knowledge graph (entities and relationships) |
| `skill_list` / `skill_get` / `skill_run_context` | Reusable skills with memory-backed context |
| `team_list` | The teams you belong to |
| `mcp_config_list` / `mcp_config_get` | Per-scope configuration |

## Why Kognite

- **Benchmarked end-to-end, honestly.** LoCoMo through the real ingestion pipeline, answered from the live API, judged by GPT-4o — same judge as Mem0's published numbers, so they're directly comparable. Details: [kognite.dev/benchmarks](https://kognite.dev/benchmarks).
- **A knowledge graph, not a vector dump.** Facts resolve to entities and relationships; recall walks the graph, not just embeddings.
- **Memory that stays correct.** A newer fact supersedes the one it contradicts; you can still ask what was true at an earlier date.

---

Questions or issues with the hosted server: [kognite.dev](https://kognite.dev) · this repo only tracks the public manifest.
