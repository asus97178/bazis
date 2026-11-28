# http — HTTP-сервер

**Значение:** объект с опциями: `{ health: true }`; `{}` — сервер с настройками по умолчанию  
**Если не указать:** HTTP-сервера нет

```ts
@App({ modules: [AppModule], http: { prefix: "api", health: true } })
```

## Порт и адрес

Порт и адрес в коде не пишут: они приходят из окружения, как любые
[настройки](../../module/config/configuration.md).

| Настройка | Переменная | По умолчанию |
| --- | --- | --- |
| `http.port` | `BAZIS_HTTP__PORT` | `3000` |
| `http.host` | `BAZIS_HTTP__HOST` | `127.0.0.1`; в `production` — `0.0.0.0` |

```bash
BAZIS_HTTP__PORT=3100 bunx bazis dev
```

При разработке сервер виден только с вашей машины. В production он слушает
все интерфейсы, как и нужно в контейнере. Если перед приложением на том же
сервере стоит nginx, задайте `BAZIS_HTTP__HOST=127.0.0.1`.

## Опции `http`

| Опция | По умолчанию | Что задаёт |
| --- | --- | --- |
| `port` | Из переменной `BAZIS_HTTP__PORT`, иначе `3000` | Порт прямо в коде: `port: 8080`. Если указан, переменная `BAZIS_HTTP__PORT` больше не действует, и сменить порт на сервере без правки кода нельзя. Поэтому порт обычно задают переменной (см. [Порт и адрес](#порт-и-адрес)), а в коде пишут только `port: 0` — «любой свободный порт», например для тестов |
| `hostname` | Из переменной `BAZIS_HTTP__HOST` | Адрес прямо в коде: `hostname: "127.0.0.1"`. Если указан, переменная `BAZIS_HTTP__HOST` больше не действует. Обычно адрес задают переменной |
| `prefix` | — | Общий префикс маршрутов: `prefix: "api"` → `/api/tasks` |
| `health` | Выключено | `true` — маршрут `GET /health` |
| `docs` | Вне production | Документация API: `/docs` и `/docs/openapi.json`; `false` — выключить, `true` — включить и в production |
| `middleware` | — | Глобальные [middleware](../../module/controllers/middleware.md) |
| `accessLog` | Выключено | Журнал запросов |
| `cors` | Выключено | [CORS](../../module/controllers/middleware.md#cors-и-журнал-запросов) |
| `securityHeaders` | Включены | Заголовки безопасности; `false` — выключить |
| `maxBodyBytes` | 1 МиБ | Предел размера тела запроса; больше — `413` |
| `exposeErrorDetails` | Вне production | Текст и стек ошибки в ответе `500` — см. [Обработку ошибок](../../module/controllers/errors.md) |
| `errorHandler` | — | Уведомления о неожиданных ошибках, своя запись в журнал, `status` — коды для своих ошибок |
| `authorize` | — | Проверки для всех маршрутов — [закрыто по умолчанию](../../module/controllers/authorization.md#закрыто-по-умолчанию) |
| `versioning` | Версия в пути | [Версионирование API](../../module/controllers/versioning.md) |
| `idleTimeoutSeconds` | 10 (Bun) | Простой соединения клиента |
| `trustedProxies` | — | Прокси, которым можно верить в `X-Forwarded-For`, например `["127.0.0.1"]` для nginx |

## Примеры

### Префикс и `/health`

```ts
@App({ modules: [AppModule], http: { prefix: "api", health: true } })
```

```text
GET /api/tasks  → 200 [...]
GET /tasks      → 404
GET /health     → 200 {"healthy":true,"checks":[]}
```

`/health` и `/docs` не зависят от `prefix`: контроллеры переезжают на
`/api/...`, а `GET /health` остаётся на месте.

### Закрыть все маршруты

```ts
import { signedIn } from "./auth/checks";

@App({ modules: [AppModule], http: { authorize: signedIn } })
```

Теперь любой маршрут без токена отвечает `403`. Открытые маршруты помечают
`@AllowAnonymous()`. `/health` и `/docs` остаются открытыми. Как написать
`signedIn` — в [Авторизации](../../module/controllers/authorization.md).

### Фронтенд на другом домене

```ts
@App({
  modules: [AppModule],
  http: { cors: { origin: ["https://app.example.com", "https://admin.example.com"] } },
})
```

Ответы получают `Access-Control-Allow-Origin` для этих доменов, на запросы
`OPTIONS` от браузера bazis отвечает сам.

### За nginx

```ts
@App({ modules: [AppModule], http: { trustedProxies: ["127.0.0.1"] } })
```

Теперь `ctx.clientIp` — адрес посетителя из `X-Forwarded-For`, а не адрес
nginx. Подделать его, обратившись к приложению напрямую, нельзя: заголовку
верят, только если запрос пришёл с перечисленного адреса.

### Документация API в production

```ts
@App({ modules: [AppModule], http: { docs: true } })
```

По умолчанию `/docs` есть только при разработке. С `docs: true` он работает и
на сервере; `docs: false` выключает его везде.

### Ошибки — в трекер

```ts
@App({
  modules: [AppModule],
  http: {
    errorHandler: {
      onUnexpectedError: (ctx, error) => tracker.capture(error, { path: ctx.request.url }),
    },
  },
})
```

Вызывается для каждой неожиданной ошибки: клиент получает `500`, ошибка
пишется в журнал, как обычно, и дополнительно уходит в трекер.

### Журнал запросов

```ts
@App({ modules: [AppModule], http: { accessLog: true } })
```

```text
info: GET /api/tasks 200 0.2ms {"method":"GET","path":"/api/tasks","status":200,"durationMs":0.22,"clientIp":"127.0.0.1"}
```

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
