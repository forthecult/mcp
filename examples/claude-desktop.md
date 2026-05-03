# Claude Desktop (stdio)

1. Install or update the MCP package is handled by your config command (`npx` pulls `@forthecult/mcp` on first run).
2. Open Claude Desktop MCP settings and add a **stdio** server:
   - **Command:** `npx`
   - **Args:** `-y`, `@forthecult/mcp`
   - **Environment:** optional `FORTHECULT_API_BASE_URL=https://forthecult.store/api` (or your agent subdomain base + `/api`).
3. Restart Claude Desktop if required by your version.

If your build supports **remote MCP** instead, point it at `https://mcp.forthecult.store` and path `/mcp` per your client’s remote MCP docs.
