# MCP

Model Context Protocol servers are defined in **`.wuji/mcp.json`** (same shape as Cursor `mcpServers`).

```bash
wuji mcp list
wuji mcp start <name> --stdio
wuji mcp start <name> --http
```

## Import from Cursor

```bash
wuji mcp --import
wuji mcp --import ~/.cursor/mcp.json list
```

## OpenCode

```bash
wuji mcp sync opencode
wuji mcp sync opencode --http
```

Full surface: `wuji mcp --help`.
