# semble-mcp

> **Moved:** Active development and the canonical server now live in [mochunab/agent-toolkit — mcp/semble](https://github.com/mochunab/agent-toolkit/tree/main/mcp/semble).
> Use the [new installation and migration guide](https://github.com/mochunab/agent-toolkit/blob/main/mcp/semble/README.md).
> This repository preserves the original server for existing installations; future changes belong in Agent Toolkit.

MCP server wrapping [semble_rs](https://github.com/ArcadeLabsInc/semble) for hybrid BM25+semantic code search.

## Tools

| Tool | Description |
|------|-------------|
| `search` | Hybrid BM25+semantic code search. Returns ranked snippets with line numbers |
| `find_related` | Find code similar to a specific file location |
| `deps` | Show file imports and defined symbols |
| `impact` | Show all files transitively affected if a file changes |

## Requirements

- `semble_rs` binary installed at `~/.cargo/bin/semble_rs`
- Node.js 18+

## Setup

```bash
npm install
```

### Claude Code MCP config

Add to `settings.local.json`:

```json
{
  "mcpServers": {
    "semble": {
      "command": "node",
      "args": ["/path/to/semble-mcp/server.mjs"]
    }
  }
}
```

## Usage

Once configured, Claude Code can use semble tools for token-efficient code search (~93% token savings vs raw file reads).

- `search` — query with symbol names or natural language, `compact=true` recommended
- `find_related` — discover related logic from a file location (e.g. `src/auth.ts:42`)
- `deps` — analyze a file's imports and exports
- `impact` — pre-refactoring impact analysis
