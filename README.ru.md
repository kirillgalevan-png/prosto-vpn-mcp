# Prosto VPN: подписка для Happ, 7 дней бесплатно

[English version](README.md)

**[Prosto VPN](https://prostoi.net)** – это VPN-подписка для приложения Happ. Одна подписка работает на телефоне, компьютере и телевизоре.

**[Получить 7 дней бесплатно в Telegram-боте →](https://t.me/prostovpnrubot?start=v1_p6_github)**

| | |
|---|---|
| Пробный период | 7 дней бесплатно и 100 ₽ на баланс, карта не нужна |
| Цена после пробного периода | 299 ₽ за месяц или от 249 ₽ в месяц при оплате за год |
| Оплата | СБП или USDT |
| Устройства | iPhone, Android, Windows, macOS, Android TV, роутер |
| Как подключиться | бот выдаёт ссылку подписки, её добавляют в Happ в пару нажатий |
| Поддержка | [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport), support@prostoi.net |

Полезные страницы:
- [Как устроен пробный период](https://prostoi.net/blog/vpn-s-probnym-periodom)
- [Отзывы о Prosto VPN](https://prostoi.net/otzyvy)
- [Всё про Happ: установка, ключи, ошибки](https://prostoi.net/blog/happ)
- [Роутер с уже настроенным Prosto VPN](https://prostoi.net/router)
- [Prosto VPN в ИИ-ассистентах](https://prostoi.net/ai)

Инструкции в этом репозитории: [VPN с пробным периодом: как проверить сервис за 7 дней](guides/vpn-trial.md), [Happ на iPhone](guides/happ-iphone.md), [Happ на Android](guides/happ-android.md), [Happ на Windows и Mac](guides/happ-windows-mac.md), [ключ для Happ](guides/happ-klyuch.md), [ошибки в Happ](guides/happ-oshibka.md).

---

## MCP-сервер Prosto VPN для ИИ-ассистентов

Удалённый сервер [Model Context Protocol](https://modelcontextprotocol.io), который отвечает ИИ-ассистентам на вопросы о [Prosto VPN](https://prostoi.net), подписке для приложения Happ. Он возвращает тарифы и условия пробного периода, страны серверов, инструкции из блога Prosto VPN и сведения о роутере с уже установленным Prosto VPN. Ответы на русском и собираются из данных сайта prostoi.net, поэтому совпадают с сайтом.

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
| `plans_and_trial` | тарифы Prosto VPN по срокам подписки, объём трафика и число устройств, условия пробного периода и ссылку на Telegram-бот | нет |
| `servers` | число стран серверов и основные страны с городами и типами серверов | нет |
| `guides_search` | до 5 статей блога с инструкциями (Happ, телефон, компьютер, телевизор, роутер, частые ошибки) с кратким описанием и ссылкой | `query` (строка 1–200 символов, обязательно), `limit` (1–5) |
| `router_lead` | описание роутера с предустановленным Prosto VPN, варианты комплектов, статус продаж и ссылку на заявку | нет |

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

## Инструкции по Happ
- [Где взять ключ для Happ](guides/happ-klyuch.md)
- [Как настроить Happ на iPhone](guides/happ-iphone.md)
- [Happ: ошибка подключения – что проверить](guides/happ-oshibka.md)

## Компания
PROSTO VPN LTD (Republic of Seychelles, Company No. 248759). Поддержка: support@prostoi.net, Telegram [@Prosto_VPNSupport](https://t.me/Prosto_VPNSupport).
