# Installing the Prosto VPN MCP Server

Technical instructions for MCP clients and agents.

This is a hosted remote read-only server (`v0.3.2`). Do not clone, build, or run local code; no API key or authentication is required.

1. Configure a remote MCP server:
   - name: `prosto-vpn`
   - transport: Streamable HTTP (`streamableHttp` / `http`)
   - url: `https://mcp.prostoi.net/mcp`
   - headers: none
2. JSON entry for `mcpServers` clients:
   ```json
   {
     "mcpServers": {
       "prosto-vpn": {
         "type": "streamableHttp",
         "url": "https://mcp.prostoi.net/mcp"
       }
     }
   }
   ```
   If the client does not accept `type`, omit it and keep `url`.
3. Verify the connection via `tools/list`. Twelve read-only tools are expected on `/mcp`: `plans_and_trial`, `free_trial`, `payment_methods`, `setup_for_device`, `connection_help`, `servers`, `guides_search`, `router_info`, `service_status`, `internet_status`, `white_lists`, `create_own_vpn` (or 3 tools on `/openai/mcp`: `servers`, `guides_search`, `router_info`).
4. Health endpoint: `https://mcp.prostoi.net/health` returns JSON with `"ok": true`.

All tools accept an optional `lang` parameter (`ru`, `en`, `zh`, `vi`, `tr`, `de`, `es`, `ar`, `th`; Russian by default). The server does not collect or require personal data.
