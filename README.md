# Prosto VPN MCP server

[Русская версия](README.ru.md)

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that answers questions about [Prosto VPN](https://prostoi.net), a VPN service for phones, computers and TVs that connects through the Happ, INCY or v2RayTun app. It returns plans and trial terms, server countries, setup guides from the Prosto VPN blog and information about a router with Prosto VPN preinstalled. Answers are in Russian and are built from the data published on prostoi.net, so they match the website.

This repository contains the description and connection settings only. The server itself is hosted by Prosto VPN, so there is nothing to install or run.

| | |
|---|---|
| Endpoint | `https://mcp.prostoi.net/mcp` |
| Transport | Streamable HTTP |
| Authentication | none |
| Access | read-only |
| Privacy policy | https://mcp.prostoi.net/privacy |
| Registry name | `net.prostoi/vpn` |

## Tools

All tools are read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`) and return Markdown text together with `structuredContent`.

| Tool | What it returns | Parameters |
|---|---|---|
| `plans_and_trial` | Prosto VPN plans for each subscription period, traffic and device limits, trial terms | none |
| `free_trial` | Trial terms (length, balance bonus, whether a card is needed) and the steps to start it in the Telegram bot | none |
| `payment_methods` | Payment methods, price for each period and refund terms from the public offer | none |
| `setup_for_device` | Happ setup steps for one device and a link to the full guide | `device` (required: `iphone`, `android`, `windows`, `mac`, `tv`, `router`) |
| `connection_help` | What to check first when the VPN does not connect or Happ shows an error, related articles and the support contact | `problem` (string, up to 200 characters, optional) |
| `servers` | The number of server countries, the main countries with cities and server types, servers for mobile networks and auto-select | none |
| `guides_search` | Up to 5 blog articles with setup guides (Happ, phones, computers, TVs, routers, common errors) with a short summary and a link | `query` (string, 1–200 characters, required), `limit` (1–5) |
| `router_info` | The router with Prosto VPN preinstalled: bundles, sales status and a link to the router page | none |

## Connect

### Claude (claude.ai and desktop app)
Settings → Connectors → Add custom connector, then paste `https://mcp.prostoi.net/mcp`.

### Claude Code
```bash
claude mcp add --transport http prosto-vpn https://mcp.prostoi.net/mcp
```

### VS Code
```bash
code --add-mcp '{"name":"prosto-vpn","type":"http","url":"https://mcp.prostoi.net/mcp"}'
```

### Cursor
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

### Any other MCP client
Use a Streamable HTTP connection to `https://mcp.prostoi.net/mcp` without authentication. A health check is available at `https://mcp.prostoi.net/health`.

## Example questions
- What plans does Prosto VPN have and is there a trial?
- Which countries does Prosto VPN have servers in?
- How do I set up Happ on a TV?
- Is there a router with Prosto VPN already configured?

## Privacy
The server does not ask for personal data and does not store conversations. What is written to logs and for how long is described in the [privacy policy](https://mcp.prostoi.net/privacy).

## Support
Questions about the service: Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport) or [prostoi.net](https://prostoi.net). Issues with this description can be reported in this repository.

## Free tools
Free browser tools on prostoi.net, no sign-up and no subscription needed (pages in Russian):
- [Internet speed test](https://prostoi.net/speedtest) – download, upload and ping
- [What is my IP](https://prostoi.net/moy-ip) – IP address, country and provider
- [VPN check](https://prostoi.net/proverka-vpn) – whether the VPN hides your IP, WebRTC leak test
- [QR code generator](https://prostoi.net/qr-kod) – a QR code from a link or text
- [All tools](https://prostoi.net/instrumenty)

The MCP server does not run these checks itself: a speed or IP test only makes sense from the user's own device, so the server links to the tools instead.

## Happ guides (in Russian)
- [Where to get a key for Happ](guides/happ-klyuch.md)
- [How to set up Happ on iPhone](guides/happ-iphone.md)
- [Happ connection error: what to check](guides/happ-oshibka.md)
- INCY, a free client for phones and computers: [setup guide](https://prostoi.net/blog/incy) (on prostoi.net)

## Operator
PROSTO VPN LTD (Republic of Seychelles, Company No. 248759). Support: support@prostoi.net, Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport).

## License
[MIT](LICENSE)

## How to verify the server

The endpoint is public and needs no credentials, so every claim in this README can be checked with `curl`.

Health and the list of served profiles:
```bash
curl -s https://mcp.prostoi.net/health
```

Protocol handshake (stateless requests are accepted, no session is required):
```bash
curl -s https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```
Expected: `serverInfo.name` is `prosto-vpn`, capabilities list `tools`.

List the tools and compare them with [`tools.json`](tools.json):
```bash
curl -s https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Call a tool:
```bash
curl -s https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"servers","arguments":{}}}'
```
Expected: a text block in Russian that starts with `Prosto VPN:` and lists server countries, plus `structuredContent` with the same data. The server only reads public data from prostoi.net: there are no write tools, no sign-in and no personal data in requests.

## About Prosto VPN

[Prosto VPN](https://prostoi.net) is a VPN service for phones, computers and TVs that connects through the Happ, INCY or v2RayTun app. It is operated by PROSTO VPN LTD (Republic of Seychelles, Company No. 248759). The website and support are in Russian. Support: support@prostoi.net.

Setup guides in this repository (in Russian): [how the trial works](guides/vpn-trial.md), [Happ on iPhone](guides/happ-iphone.md), [Happ on Android](guides/happ-android.md), [Happ on Windows and Mac](guides/happ-windows-mac.md), [subscription key](guides/happ-klyuch.md), [Happ errors](guides/happ-oshibka.md).

## What is in this repository

The server itself runs on the Prosto VPN side; this repository holds its public description so that the endpoint can be reviewed and connected: `server.json` (official MCP Registry entry), `tools.json` (tool names, input schemas and annotations as returned by `tools/list`), `.mcp.json` and `gemini-extension.json` (client configuration), `llms-install.md` (installation notes for agents). All tools are read-only and return public data from prostoi.net; the server does not ask for personal data and does not accept payments.
