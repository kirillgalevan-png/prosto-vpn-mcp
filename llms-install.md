# Installing the Prosto VPN MCP Server

Technical instructions for MCP clients and agents.

This is a hosted remote read-only server (`v0.5.0`). Do not clone, build, or run local code; no API key or authentication is required.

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
3. Verify the connection via `tools/list`. 28 read-only tools are expected on `/mcp`: `plans_and_trial`, `free_trial`, `payment_methods`, `setup_for_device`, `connection_help`, `servers`, `guides_search`, `router_info`, `service_status`, `internet_status`, `white_lists`, `create_own_vpn`, `password_generator`, `qr_code`, `speed_test_help`, `check_vpn_help`, `my_ip_help`, `mic_camera_help`, `city_history`, `service_history`, `service_in_city`, `latest_news`, `recommend_app`, `compare_plans`, `outages_digest`, `isp_lookup`, `server_picker`, `internet_report` (or 16 tools on `/openai/mcp`: `servers`, `guides_search`, `router_info`, `internet_status`, `service_status`, `white_lists`, `my_ip_help`, `speed_test_help`, `check_vpn_help`, `mic_camera_help`, `password_generator`, `qr_code`, `latest_news`, `isp_lookup`, `server_picker`, `internet_report`).
4. Health endpoint: `https://mcp.prostoi.net/health` returns JSON with `"ok": true`.

All tools accept an optional `lang` parameter (`ru`, `en`, `zh`, `vi`, `tr`, `de`, `es`, `ar`, `th`; Russian by default). The server does not collect or require personal data.
