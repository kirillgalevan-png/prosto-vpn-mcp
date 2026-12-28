# Prosto VPN MCP Server

[Русская версия](README.ru.md)

Read-only remote [Model Context Protocol](https://modelcontextprotocol.io) server (`v0.5.0`) for Prosto VPN (`prostoi.net`): returns structured reference data on plans, 70+ server countries, Happ client setup, and live service/city outage status.

This repository contains the server specification, tool schemas, and client configuration only. The endpoint is hosted remotely; no local installation or credentials are required.

## Connection

| Field | Value |
|---|---|
| Endpoint | `https://mcp.prostoi.net/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Access | Read-only |
| Privacy | [https://mcp.prostoi.net/privacy](https://mcp.prostoi.net/privacy) (no user data stored) |
| Registry name | `net.prostoi/vpn` |
| Version | `0.5.0` |
| Server card | [https://mcp.prostoi.net/.well-known/mcp/server-card.json](https://mcp.prostoi.net/.well-known/mcp/server-card.json) |
| Source data | [https://prostoi.net/llms.txt](https://prostoi.net/llms.txt) · [`server.json`](server.json) · [`tools.json`](tools.json) |

Profiles: `/mcp` exposes 28 tools; `/openai/mcp` exposes 16 tools (`servers`, `guides_search`, `router_info`, `internet_status`, `service_status`, `white_lists`, `my_ip_help`, `speed_test_help`, `check_vpn_help`, `mic_camera_help`, `password_generator`, `qr_code`, `latest_news`, `isp_lookup`, `server_picker`, `internet_report`).

## Tools (`/mcp`, 28 tools)

All tools accept an optional `lang` parameter (`ru`, `en`, `zh`, `vi`, `tr`, `de`, `es`, `ar`, `th`; defaults to Russian) and declare `readOnlyHint: true` and `destructiveHint: false`. `idempotentHint` is `true` for every tool except `password_generator` (`false`: each call returns a new password).

| Tool | Description | Parameters | Annotations |
|---|---|---|---|
| `plans_and_trial` | Subscription periods, traffic limits, device count, and trial terms | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `free_trial` | Trial parameters (duration, balance credit, card requirement) and activation steps | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `payment_methods` | Supported payment methods (SBP or USDT), period pricing, and refund policy | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `setup_for_device` | Happ setup instructions for a specific platform | `device` (`iphone`\|`android`\|`windows`\|`mac`\|`tv`\|`router`, required), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `connection_help` | Diagnostic steps for connection or Happ client errors | `problem?` (string, ≤200 chars), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `servers` | Server geography across 70+ countries, cities, and server types | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `guides_search` | Search documentation articles on client setup and troubleshooting | `query` (string, 1–200 chars, required), `limit?` (int 1–5), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `router_info` | Preconfigured router bundle specifications and availability status | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `service_status` | Live availability status for tracked Russian services or general internet | `service` (enum slug, required), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `internet_status` | Live internet status and outage telemetry by Russian city | `city?` (string), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `white_lists` | Regional mobile allowlist status by city or service | `query?` (string), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `create_own_vpn` | B2B white-label 50/50 partner program parameters and revenue calculator | `audience?`, `conversion_pct?`, `price_rub?`, `retention_pct?`, `months?` (`1`\|`2`\|`3`\|`6`\|`12`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `password_generator` | Random password (8–64 chars) with selectable character sets | `length?` (int 8–64), `uppercase?`, `lowercase?`, `digits?`, `symbols?`, `exclude_ambiguous?` (boolean), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `qr_code` | QR code for a text or URL as ASCII and/or inline SVG | `text?` (string, ≤106 UTF-8 bytes), `format?` (`ascii`\|`svg`\|`both`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `speed_test_help` | Guide and link to the browser speed test page (the server measures nothing) | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `check_vpn_help` | Guide and link to the browser VPN check page (IP, WebRTC, DNS) | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `my_ip_help` | Guide and link to the browser My IP page | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `mic_camera_help` | Guide and links to the browser microphone and camera test pages | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `city_history` | 24h or 7d internet availability history for a Russian city | `city?` (string), `period?` (`24h`\|`7d`), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `service_history` | 24h or 7d availability history for a monitored Russian service | `service` (string, required), `period?` (`24h`\|`7d`), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `service_in_city` | Status of a monitored Russian service in a specific city | `service` (string, required), `city` (string, required), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `latest_news` | Latest internet and service outage news feed | `topic?`, `city?`, `service?` (string), `limit?` (1–20), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `recommend_app` | Recommended client app (Happ, INCY or v2RayTun) and setup guide for a device | `device` (string, 1–40 chars, required), `scenario?` (`single`\|`family`\|`router`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `compare_plans` | Comparison of 1, 3, 6 and 12 month plans with monthly equivalents | `months?` (int 1–12), `budget_rub?` (number), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `outages_digest` | Digest of confirmed service outages and recent internet status news | `topic?` (string), `limit?` (int 1–10), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `isp_lookup` | Network type of a public IPv4 or IPv6 address: provider network, hosting, or a Prosto VPN server | `ip?` (string, ≤64 chars), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `server_picker` | Up to three example server countries to measure for video, games or work, with a link to the picker page | `purpose?` (`video`\|`games`\|`work`\|`general`), `country?` (string, ≤60 chars), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `internet_report` | Report on availability of monitored Russian services over the observation window | `service?` (string, ≤40 chars), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |

Full input schemas are recorded in [`tools.json`](tools.json).

## Client configuration

### Claude (claude.ai / Desktop / Claude Code)
- **Web / Desktop:** Settings → Connectors → Add custom connector → `https://mcp.prostoi.net/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http prosto-vpn https://mcp.prostoi.net/mcp
  ```

### ChatGPT
- Developer Mode → Create MCP Connector → URL `https://mcp.prostoi.net/openai/mcp` (16-tool profile) or `https://mcp.prostoi.net/mcp` (28-tool profile), Authentication: None.

### Cursor (and generic `mcpServers` JSON clients)
Add to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "prosto-vpn": {
      "url": "https://mcp.prostoi.net/mcp"
    }
  }
}
```

## Verification (`curl`)

### 1. Initialize handshake
```bash
curl -sS -X POST https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

### 2. List tools (`tools/list`)
```bash
curl -sS -X POST https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

Abbreviated live response:
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "plans_and_trial",
        "annotations": {
          "title": "Prosto VPN plans and trial period",
          "readOnlyHint": true,
          "destructiveHint": false,
          "openWorldHint": false,
          "idempotentHint": true
        }
      },
      { "name": "free_trial" },
      { "name": "payment_methods" },
      { "name": "setup_for_device" },
      { "name": "connection_help" },
      { "name": "servers" },
      { "name": "guides_search" },
      { "name": "router_info" },
      { "name": "service_status", "annotations": { "readOnlyHint": true, "openWorldHint": true } },
      { "name": "internet_status", "annotations": { "readOnlyHint": true, "openWorldHint": true } },
      { "name": "white_lists", "annotations": { "readOnlyHint": true, "openWorldHint": true } },
      { "name": "create_own_vpn" }
    ]
  }
}
```

Health check: `curl -sS https://mcp.prostoi.net/health`.

## Operator & License

Operator: PROSTO VPN LTD (Republic of Seychelles, Company No. 248759) – support@prostoi.net, Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport). License: [MIT](LICENSE).
