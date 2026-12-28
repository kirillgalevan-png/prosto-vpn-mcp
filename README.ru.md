# MCP-сервер Prosto VPN

[English version](README.md)

Удалённый read-only сервер [Model Context Protocol](https://modelcontextprotocol.io) (`v0.5.0`) для Prosto VPN (`prostoi.net`): возвращает структурированные справочные данные о тарифах, серверах в 70+ странах, настройке подписки в приложении Happ и текущем статусе доступности сервисов и сети.

В этом репозитории находятся только спецификация сервера, схемы инструментов и настройки подключения. Сервер работает удалённо; локальная установка и ключи доступа не требуются.

## Подключение

| Параметр | Значение |
|---|---|
| Endpoint | `https://mcp.prostoi.net/mcp` |
| Транспорт | Streamable HTTP |
| Авторизация | Не требуется |
| Доступ | Только чтение (`read-only`) |
| Конфиденциальность | [https://mcp.prostoi.net/privacy](https://mcp.prostoi.net/privacy) (персональные данные не сохраняются) |
| Имя в реестре | `net.prostoi/vpn` |
| Версия | `0.5.0` |
| Карточка сервера | [https://mcp.prostoi.net/.well-known/mcp/server-card.json](https://mcp.prostoi.net/.well-known/mcp/server-card.json) |
| Источники данных | [https://prostoi.net/llms.txt](https://prostoi.net/llms.txt) · [`server.json`](server.json) · [`tools.json`](tools.json) |

Профили: `/mcp` – 28 инструментов; `/openai/mcp` – 16 инструментов (`servers`, `guides_search`, `router_info`, `internet_status`, `service_status`, `white_lists`, `my_ip_help`, `speed_test_help`, `check_vpn_help`, `mic_camera_help`, `password_generator`, `qr_code`, `latest_news`, `isp_lookup`, `server_picker`, `internet_report`).

## Инструменты (`/mcp`, 28 инструментов)

Все инструменты принимают необязательный параметр `lang` (`ru`, `en`, `zh`, `vi`, `tr`, `de`, `es`, `ar`, `th`; по умолчанию русский) и объявляют `readOnlyHint: true` и `destructiveHint: false`. `idempotentHint` равен `true` у всех инструментов, кроме `password_generator` (`false`: каждый вызов возвращает новый пароль).

| Инструмент | Что возвращает | Параметры | Аннотации |
|---|---|---|---|
| `plans_and_trial` | Сроки подписки, лимиты трафика и устройств, условия пробного периода | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `free_trial` | Параметры пробного периода (срок, бонус на баланс, требование карты) и порядок активации | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `payment_methods` | Способы оплаты (СБП или USDT), стоимость по срокам и условия возврата | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `setup_for_device` | Шаги настройки приложения Happ для выбранной платформы | `device` (`iphone`\|`android`\|`windows`\|`mac`\|`tv`\|`router`, обязательный), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `connection_help` | Диагностика при ошибках подключения или работы клиента Happ | `problem?` (строка, ≤200 символов), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `servers` | География серверов в 70+ странах, города и типы серверов | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `guides_search` | Поиск по справочным материалам настройки и диагностики | `query` (строка, 1–200 символов, обязательный), `limit?` (целое 1–5), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `router_info` | Параметры комплектов роутера с предустановленным клиентом и статус доступности | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `service_status` | Текущий статус доступности отслеживаемых сервисов в РФ или интернета | `service` (slug из списка, обязательный), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `internet_status` | Текущий статус интернета и данные о перебоях по городам РФ | `city?` (строка), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `white_lists` | Статус региональных белых списков по городу или сервису | `query?` (строка), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `create_own_vpn` | Условия партнёрской программы 50/50 (white-label) и расчёт модели | `audience?`, `conversion_pct?`, `price_rub?`, `retention_pct?`, `months?` (`1`\|`2`\|`3`\|`6`\|`12`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `password_generator` | Случайный пароль (8–64 символа) с выбором наборов символов | `length?` (int 8–64), `uppercase?`, `lowercase?`, `digits?`, `symbols?`, `exclude_ambiguous?` (boolean), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `qr_code` | QR-код для текста или ссылки: ASCII и (или) встроенный SVG | `text?` (string, ≤106 байт UTF-8), `format?` (`ascii`\|`svg`\|`both`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `speed_test_help` | Инструкция и ссылка на страницу проверки скорости в браузере (сервер ничего не измеряет) | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `check_vpn_help` | Инструкция и ссылка на страницу проверки VPN в браузере (IP, WebRTC, DNS) | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `my_ip_help` | Инструкция и ссылка на страницу «Мой IP» | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `mic_camera_help` | Инструкция и ссылки на страницы проверки микрофона и камеры | `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `city_history` | История доступности интернета в городе России за 24 часа или 7 дней | `city?` (string), `period?` (`24h`\|`7d`), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `service_history` | История доступности отслеживаемого сервиса за 24 часа или 7 дней | `service` (string, обязательный), `period?` (`24h`\|`7d`), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `service_in_city` | Состояние отслеживаемого сервиса в конкретном городе | `service` (string, обязательный), `city` (string, обязательный), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `latest_news` | Лента свежих новостей о сбоях интернета и сервисов | `topic?`, `city?`, `service?` (string), `limit?` (1–20), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `recommend_app` | Рекомендуемое приложение (Happ, INCY или v2RayTun) и инструкция для устройства | `device` (string, 1–40 символов, обязательный), `scenario?` (`single`\|`family`\|`router`), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `compare_plans` | Сравнение тарифов на 1, 3, 6 и 12 месяцев с ценой за месяц | `months?` (int 1–12), `budget_rub?` (number), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `outages_digest` | Сводка подтверждённых сбоев сервисов и свежих новостей о состоянии интернета | `topic?` (string), `limit?` (int 1–10), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `isp_lookup` | Тип сети публичного адреса IPv4 или IPv6: сеть провайдера, хостинг или сервер Prosto VPN | `ip?` (string, ≤64 символов), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |
| `server_picker` | До трёх примеров стран для замера под видео, игры или работу и ссылка на страницу подбора | `purpose?` (`video`\|`games`\|`work`\|`general`), `country?` (string, ≤60 символов), `lang?` | `readOnlyHint: true`, `openWorldHint: false` |
| `internet_report` | Отчёт о доступности отслеживаемых сервисов Рунета за окно наблюдений | `service?` (string, ≤40 символов), `lang?` | `readOnlyHint: true`, `openWorldHint: true` |

Полные JSON-схемы входных параметров приведены в [`tools.json`](tools.json).

## Подключение в клиентах

### Claude (claude.ai / Desktop / Claude Code)
- **Web / Desktop:** Settings → Connectors → Add custom connector → `https://mcp.prostoi.net/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http prosto-vpn https://mcp.prostoi.net/mcp
  ```

### ChatGPT
- Developer Mode → Create MCP Connector → URL `https://mcp.prostoi.net/openai/mcp` (профиль из 16 инструментов) или `https://mcp.prostoi.net/mcp` (28 инструментов), авторизация: None.

### Cursor (и клиенты с конфигом `mcpServers`)
Добавьте в `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "prosto-vpn": {
      "url": "https://mcp.prostoi.net/mcp"
    }
  }
}
```

## Проверка (`curl`)

### 1. Рукопожатие `initialize`
```bash
curl -sS -X POST https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

### 2. Список инструментов `tools/list`
```bash
curl -sS -X POST https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

Сокращённый ответ живого сервера:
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

Проверка доступности: `curl -sS https://mcp.prostoi.net/health`.

## Оператор и лицензия

Оператор: PROSTO VPN LTD (Республика Сейшелы, рег. № 248759) – support@prostoi.net, Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport). Лицензия: [MIT](LICENSE).
