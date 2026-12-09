# Installing the Prosto VPN MCP server

Notes for AI agents (Cline and others) that set up this server for a user.

This is a hosted remote server. Do not clone, build or run anything: there is no code to install and no API key is needed.

1. Add a remote MCP server with these settings:
   - name: `prosto-vpn`
   - transport: Streamable HTTP (`streamableHttp` / `http`)
   - url: `https://mcp.prostoi.net/mcp`
   - headers: none
2. For clients that use an `mcpServers` JSON file, the entry is:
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
3. Check the connection by listing tools. Eight read-only tools are expected: `plans_and_trial`, `free_trial`, `payment_methods`, `setup_for_device`, `connection_help`, `servers`, `guides_search`, `router_info`. A quick test call is `guides_search` with `{"query": "happ на телевизор", "limit": 3}`.
4. If the connection fails, open `https://mcp.prostoi.net/health`: it should return JSON with `"ok": true`.

Answers are in Russian. The server does not need the user's personal data, so do not ask for it.
