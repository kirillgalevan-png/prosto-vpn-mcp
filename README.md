# Prosto VPN: a subscription for the Happ app, 7 days free

[Русская версия](README.ru.md)

**[Prosto VPN](https://prostoi.net/ai)** is a VPN subscription for the Happ app. One subscription works on your phone, computer and TV.

**[Get 7 days free in the Telegram bot →](https://t.me/prostovpnrubot?start=v1_p6_github)**

| | |
|---|---|
| Trial | 7 days free and 100 RUB on your balance, no card needed |
| Price after the trial | 299 RUB per month, or from 249 RUB per month when paid yearly |
| Payment | SBP (Russian Faster Payments) or USDT |
| Devices | iPhone, Android, Windows, macOS, Android TV, router |
| How it works | the bot gives you a subscription link, you add it to Happ in a few taps |
| Support | [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport), support@prostoi.net |

The Telegram bot and the website are in Russian for now.

Useful pages (in Russian):
- [How the free trial works](https://prostoi.net/blog/vpn-s-probnym-periodom)
- [Prosto VPN reviews](https://prostoi.net/otzyvy)
- [Happ guides: setup, keys, errors](https://prostoi.net/blog/happ)
- [Router with Prosto VPN preinstalled](https://prostoi.net/router)

Guides in this repository (in Russian): [VPN with a free trial: how to test it in 7 days](guides/vpn-trial.md), [Happ on iPhone](guides/happ-iphone.md), [Happ on Android](guides/happ-android.md), [Happ on Windows and Mac](guides/happ-windows-mac.md), [Happ subscription key](guides/happ-klyuch.md), [Happ errors](guides/happ-oshibka.md).

---

## Prosto VPN MCP server for AI assistants

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that answers questions about [Prosto VPN](https://prostoi.net), a VPN subscription for the Happ app. It returns plans and trial terms, server countries, setup guides from the Prosto VPN blog and information about a router with Prosto VPN preinstalled. Answers are in Russian and are built from the data published on prostoi.net, so they match the website.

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
| `plans_and_trial` | Prosto VPN plans for each subscription period, traffic and device limits, trial terms and a link to the Telegram bot | none |
| `servers` | The number of server countries and the main countries with cities and server types | none |
| `guides_search` | Up to 5 blog articles with setup guides (Happ, phones, computers, TVs, routers, common errors) with a short summary and a link | `query` (string, 1–200 characters, required), `limit` (1–5) |
| `router_lead` | A description of the router with Prosto VPN preinstalled, bundle options, sales status and a link to leave a request | none |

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

## Happ guides (in Russian)
- [Where to get a key for Happ](guides/happ-klyuch.md)
- [How to set up Happ on iPhone](guides/happ-iphone.md)
- [Happ connection error: what to check](guides/happ-oshibka.md)

## Operator
PROSTO VPN LTD (Republic of Seychelles, Company No. 248759). Support: support@prostoi.net, Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport).

## License
[MIT](LICENSE)
