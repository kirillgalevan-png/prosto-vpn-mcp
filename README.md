# Prosto VPN MCP Server

[Русская версия](README.ru.md)

Read-only remote [Model Context Protocol](https://modelcontextprotocol.io) server (`v0.3.2`) for Prosto VPN (`prostoi.net`): returns structured reference data on plans, 70+ server countries, Happ client setup, and live service/city outage status.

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
| Version | `0.3.2` |
| Server card | [https://mcp.prostoi.net/.well-known/mcp/server-card.json](https://mcp.prostoi.net/.well-known/mcp/server-card.json) |
| Source data | [https://prostoi.net/llms.txt](https://prostoi.net/llms.txt) · [`server.json`](server.json) · [`tools.json`](tools.json) |

Profiles: `/mcp` exposes 12 tools; `/openai/mcp` exposes 3 tools (`servers`, `guides_search`, `router_info`).

## Tools (`/mcp`, 12 tools)

All tools accept an optional `lang` parameter (`ru`, `en`, `zh`, `vi`, `tr`, `de`, `es`, `ar`, `th`; defaults to Russian) and declare `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`.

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
| `service_status` | Live availability status for 36 tracked Russian services or general internet | `service` (enum slug, required), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `internet_status` | Live internet status and outage telemetry by Russian city | `city?` (string), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `white_lists` | Regional mobile allowlist status by city or service | `query?` (string), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `create_own_vpn` | B2B white-label 50/50 partner program parameters and revenue calculator | `audience?`, `conversion_pct?`, `price_rub?`, `retention_pct?`, `months?` (`1`\|`2`\|`3`\|`6`\|`12`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |

Full input schemas are recorded in [`tools.json`](tools.json).

## Client configuration

### Claude (claude.ai / Desktop / Claude Code)
- **Web / Desktop:** Settings → Connectors → Add custom connector → `https://mcp.prostoi.net/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http prosto-vpn https://mcp.prostoi.net/mcp
  ```

### ChatGPT
- Developer Mode → Create MCP Connector → URL `https://mcp.prostoi.net/openai/mcp` (3-tool profile) or `https://mcp.prostoi.net/mcp` (12-tool profile), Authentication: None.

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
