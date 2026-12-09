# MCP-сервер Prosto VPN

[English version](README.md)

Удалённый сервер [Model Context Protocol](https://modelcontextprotocol.io), который отвечает ИИ-ассистентам на вопросы о [Prosto VPN](https://prostoi.net) – VPN-сервисе для телефона, компьютера и телевизора, который подключается через приложение Happ, INCY или v2RayTun. Он возвращает тарифы и условия пробного периода, страны серверов, инструкции из блога Prosto VPN и сведения о роутере с уже установленным Prosto VPN. Ответы на русском и собираются из данных сайта prostoi.net, поэтому совпадают с сайтом.

В этом репозитории только описание и настройки подключения. Сам сервер работает на стороне Prosto VPN, так что ставить и запускать ничего не нужно.

| | |
|---|---|
| Адрес | `https://mcp.prostoi.net/mcp` |
| Транспорт | Streamable HTTP |
| Авторизация | не нужна |
| Доступ | только чтение |
| Политика конфиденциальности | https://mcp.prostoi.net/privacy |
| Имя в реестре | `net.prostoi/vpn` |

## Инструменты

Все инструменты только читают данные (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`) и возвращают текст в Markdown вместе со `structuredContent`.

| Инструмент | Что возвращает | Параметры |
|---|---|---|
| `plans_and_trial` | тарифы Prosto VPN по срокам подписки, объём трафика и число устройств, условия пробного периода | нет |
| `free_trial` | условия пробного периода (срок, бонус на баланс, нужна ли карта) и шаги его включения в Telegram-боте | нет |
| `payment_methods` | способы оплаты, стоимость по срокам и условия возврата по оферте | нет |
| `setup_for_device` | шаги настройки Happ для одного устройства и ссылку на подробную инструкцию | `device` (обязательный: `iphone`, `android`, `windows`, `mac`, `tv`, `router`) |
| `connection_help` | что проверить первым, когда VPN не подключается или Happ показывает ошибку, статьи с разбором и контакт поддержки | `problem` (строка до 200 знаков, необязательный) |
| `servers` | число стран серверов, основные страны с городами и типами серверов, серверы для мобильной сети и автовыбор | нет |
| `guides_search` | до 5 статей блога с инструкциями (Happ, телефоны, компьютеры, телевизоры, роутеры, частые ошибки) с кратким описанием и ссылкой | `query` (строка 1–200 знаков, обязательный), `limit` (1–5) |
| `router_info` | роутер с предустановленным Prosto VPN: комплекты, статус продаж и ссылку на страницу роутера | нет |

## Подключение

### Claude (claude.ai и приложение)
Настройки → Коннекторы → Добавить свой коннектор, адрес `https://mcp.prostoi.net/mcp`.

### Claude Code
```bash
claude mcp add --transport http prosto-vpn https://mcp.prostoi.net/mcp
```

### VS Code
```bash
code --add-mcp '{"name":"prosto-vpn","type":"http","url":"https://mcp.prostoi.net/mcp"}'
```

### Cursor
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

### Другие клиенты MCP
Подключение Streamable HTTP к `https://mcp.prostoi.net/mcp` без авторизации. Проверка работы сервера: `https://mcp.prostoi.net/health`.

## Примеры вопросов
- Какие тарифы у Prosto VPN и есть ли пробный период?
- В каких странах есть серверы Prosto VPN?
- Как настроить Happ на телевизоре?
- Есть ли роутер с уже настроенным Prosto VPN?

## Конфиденциальность
Сервер не просит персональные данные и не хранит переписку. Что пишется в журналы и сколько хранится, описано в [политике конфиденциальности](https://mcp.prostoi.net/privacy).

## Поддержка
Вопросы о сервисе: Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport) или [prostoi.net](https://prostoi.net). Ошибки в этом описании можно отправить в issues репозитория.

## Лицензия
[MIT](LICENSE)

## Бесплатные инструменты
Работают в браузере на prostoi.net, без регистрации и без подписки:
- [Проверка скорости интернета](https://prostoi.net/speedtest) – загрузка, отдача и пинг
- [Мой IP](https://prostoi.net/moy-ip) – IP-адрес, страна и провайдер
- [Проверка VPN](https://prostoi.net/proverka-vpn) – скрывает ли VPN ваш IP, утечка WebRTC
- [Генератор QR-кода](https://prostoi.net/qr-kod) – QR-код из ссылки или текста
- [Все инструменты](https://prostoi.net/instrumenty)

Сам MCP-сервер эти проверки не выполняет: скорость и IP имеет смысл мерить только с устройства пользователя, поэтому сервер даёт ссылки на инструменты.

## Инструкции по Happ
- [Где взять ключ для Happ](guides/happ-klyuch.md)
- [Как настроить Happ на iPhone](guides/happ-iphone.md)
- [Happ: ошибка подключения – что проверить](guides/happ-oshibka.md)
- INCY – бесплатный клиент для телефона и компьютера, инструкция: https://prostoi.net/blog/incy

## Компания
PROSTO VPN LTD (Republic of Seychelles, Company No. 248759). Поддержка: support@prostoi.net, Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport).

## Как проверить сервер

Адрес открыт и не требует ключей, поэтому всё написанное здесь можно проверить через `curl`.

Состояние и список профилей:
```bash
curl -s https://mcp.prostoi.net/health
```

Список инструментов (сравните с файлом [`tools.json`](tools.json)):
```bash
curl -s https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Вызов инструмента:
```bash
curl -s https://mcp.prostoi.net/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"servers","arguments":{}}}'
```
В ответе – текст, который начинается с «Prosto VPN:» и перечисляет страны серверов, и те же данные в `structuredContent`. Сервер только читает публичные данные prostoi.net: инструментов записи, входа и личных данных в запросах нет.

## О сервисе Prosto VPN

[Prosto VPN](https://prostoi.net) – VPN-сервис для телефона, компьютера и телевизора. Подключается через приложение Happ, INCY или v2RayTun. Оператор: PROSTO VPN LTD (Республика Сейшелы, Company No. 248759). Поддержка: support@prostoi.net.

Инструкции в этом репозитории: [как устроен пробный период](guides/vpn-trial.md), [Happ на iPhone](guides/happ-iphone.md), [Happ на Android](guides/happ-android.md), [Happ на Windows и Mac](guides/happ-windows-mac.md), [ключ для Happ](guides/happ-klyuch.md), [ошибки в Happ](guides/happ-oshibka.md).

## Что лежит в репозитории

Сам сервер работает на стороне Prosto VPN. Здесь его публичное описание, чтобы точку подключения можно было проверить: `server.json` (запись в официальном реестре MCP), `tools.json` (имена инструментов, схемы входа и аннотации, как их отдаёт `tools/list`), `.mcp.json` и `gemini-extension.json` (настройки клиентов), `llms-install.md` (заметки по установке для агентов). Все инструменты только читают публичные данные prostoi.net; сервер не просит личных данных и не принимает платежи.
