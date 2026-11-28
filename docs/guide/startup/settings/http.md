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

| Опция | По умолчанию | Что задаёт | Пример |
| --- | --- | --- | --- |
| `port` | Из переменной `BAZIS_HTTP__PORT`, иначе `3000` | Порт прямо в коде. Если указан, переменная `BAZIS_HTTP__PORT` больше не действует, и сменить порт на сервере без правки кода нельзя. Поэтому обычно порт задают переменной (см. [Порт и адрес](#порт-и-адрес)), а в коде пишут только `0` — «любой свободный порт» для тестов | `port: 0` |
| `hostname` | Из переменной `BAZIS_HTTP__HOST` | Адрес прямо в коде. Если указан, переменная `BAZIS_HTTP__HOST` больше не действует. Обычно адрес задают переменной | `hostname: "127.0.0.1"` |
| `prefix` | — | Общий префикс всех маршрутов: `/tasks` становится `/api/tasks` | `prefix: "api"` |
| `health` | Выключено | Маршрут `GET /health` для Docker и Kubernetes; можно сменить путь | `health: true`, `health: { path: "/healthz" }` |
| `docs` | Вне production | Документация API: `/docs` и `/docs/openapi.json`. `true` — включить и в production, `false` — выключить везде | `docs: true`, `docs: { title: "Задачи API" }` |
| `middleware` | — | Свои [middleware](../../module/controllers/middleware.md) для всех маршрутов | `middleware: [requestTimer]` |
| `accessLog` | Выключено | Журнал запросов: метод, путь, статус, время | `accessLog: true` |
| `cors` | Выключено | Какие сайты могут обращаться к API из браузера — [CORS](../../module/controllers/middleware.md#cors-и-журнал-запросов) | `cors: { origin: "https://app.example.com" }` |
| `securityHeaders` | Включены | Заголовки безопасности в каждом ответе. Можно донастроить или выключить | `securityHeaders: { hsts: true }`, `securityHeaders: false` |
| `maxBodyBytes` | 1 МиБ | Наибольший размер тела запроса; больше — ответ `413` | `maxBodyBytes: 10 * 1024 * 1024` |
| `exposeErrorDetails` | Вне production | Показывать текст и стек ошибки в ответе `500` — см. [Обработку ошибок](../../module/controllers/errors.md) | `exposeErrorDetails: false` |
| `errorHandler` | — | Что делать с неожиданной ошибкой: отправить в трекер, записать в журнал по-своему, выбрать код ответа | `errorHandler: { onUnexpectedError: (ctx, error) => tracker.capture(error) }` |
| `authorize` | — | Проверки для всех маршрутов — [закрыто по умолчанию](../../module/controllers/authorization.md#закрыто-по-умолчанию) | `authorize: signedIn` |
| `versioning` | Версия в пути: `/v1/...` | Откуда брать версию API: путь, параметр запроса или заголовок — [Версионирование API](../../module/controllers/versioning.md) | `versioning: { source: "header" }` |
| `idleTimeoutSeconds` | 10 (Bun) | Через сколько секунд простоя закрыть соединение клиента, от 0 до 255 | `idleTimeoutSeconds: 60` |
| `trustedProxies` | — | Прокси, которым можно верить в `X-Forwarded-For`, чтобы видеть настоящий адрес клиента | `trustedProxies: ["127.0.0.1", "10.0.0.0/8"]` |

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
