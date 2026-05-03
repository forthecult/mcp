# Remote MCP vs local (stdio)

## Remote (`https://mcp.forthecult.store`)

Use when your MCP **client supports URL / streamable HTTP** transport. The server runs on our infrastructure; you only configure the base URL and path (`/mcp`). No local Node install required.

- **Pros:** always up to date, no local process, easy for teams.
- **Cons:** requires network; client must support remote MCP for your stack.

## Local (`npx -y @forthecult/mcp`)

Use when the host only supports **stdio** MCP (typical desktop assistants). `npx` downloads the published package and runs the binary; the process calls **`https://forthecult.store/api`** (or `FORTHECULT_API_BASE_URL`) over HTTPS.

- **Pros:** works with common stdio-only integrations; you control when upgrades run (`npx` cache).
- **Cons:** outbound HTTPS from the machine running the server; keep `@forthecult/mcp` updated for fixes.

## Upstream API

Both modes proxy the **same** public storefront API. Start from **`GET /api/agent/capabilities`** (or use the MCP tool `get_agent_capabilities`) before checkout flows.
