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
| [`port`](#port-и-hostname) | Из переменной `BAZIS_HTTP__PORT`, иначе `3000` | Порт прямо в коде |
| [`hostname`](#port-и-hostname) | Из переменной `BAZIS_HTTP__HOST` | Адрес прямо в коде |
| [`prefix`](#prefix) | — | Общий префикс всех маршрутов |
| [`health`](#health) | Выключено | Маршрут проверки здоровья для Docker и Kubernetes |
| [`docs`](#docs) | Вне production | Документация API |
| [`middleware`](#middleware) | — | Свой код вокруг каждого запроса |
| [`accessLog`](#accesslog) | Выключено | Журнал запросов |
| [`cors`](#cors) | Выключено | Какие сайты могут обращаться к API из браузера |
| [`securityHeaders`](#securityheaders) | Включены | Заголовки безопасности в каждом ответе |
| [`maxBodyBytes`](#maxbodybytes) | 1 МиБ | Наибольший размер тела запроса |
| [`exposeErrorDetails`](#exposeerrordetails) | Вне production | Текст и стек ошибки в ответе `500` |
| [`errorHandler`](#errorhandler) | — | Что делать с неожиданными ошибками |
| [`authorize`](#authorize) | — | Проверки для всех маршрутов |
| [`versioning`](#versioning) | Версия в пути: `/v1/...` | Откуда брать версию API |
| [`idleTimeoutSeconds`](#idletimeoutseconds) | 10 (Bun) | Когда закрывать простаивающее соединение |
| [`trustedProxies`](#trustedproxies) | — | Каким прокси верить в `X-Forwarded-For` |

Ниже каждая опция с примером. Ответы и строки журнала в примерах получены
запуском на bazis 0.143.

### `port` и `hostname`

Порт и адрес обычно задают переменными окружения (см. [Порт и адрес](#порт-и-адрес)):
код один, а значения на ноутбуке и на сервере разные. Если написать их в
коде, переменные `BAZIS_HTTP__PORT` и `BAZIS_HTTP__HOST` перестают
действовать, и сменить порт можно будет только правкой кода.

В коде их пишут в особых случаях. Например, порт `0` — «любой свободный»,
чтобы несколько копий приложения в тестах не мешали друг другу:

```ts
@App({
  modules: [AppModule],
  http: { port: 0, hostname: "127.0.0.1" },
})
```

### `prefix`

Все маршруты контроллеров получают общий префикс. Удобно, когда на том же
домене живёт фронтенд, а API отдаётся под `/api`:

```ts
@App({
  modules: [AppModule],
  http: { prefix: "api", health: true },
})
```

```text
GET /api/tasks  → 200 [{"id":1,"title":"Купить молоко"}]
GET /tasks      → 404
GET /health     → 200 {"healthy":true,"checks":[]}
```

`/health` и документация не зависят от `prefix`: они остаются на своих местах.

### `health`

Маршрут, по которому Docker, Kubernetes или балансировщик проверяют, живо
ли приложение. Отвечает `200`, когда все проверки здоровья проходят, и `503`,
когда нет. Путь можно сменить:

```ts
@App({
  modules: [AppModule],
  infra: AppInfra,
  http: {
    health: {
      path: "/healthz",     // вместо /health
      timeoutMs: 3000,      // дольше 3 секунд — считать, что нездоров
      cacheMs: 1000,        // частые проверки не нагружают базу
    },
  },
})
```

```text
GET /healthz → 200 {"healthy":true,"checks":[]}
GET /health  → 404
```

Какие проверки попадают в ответ — в [Проверках здоровья](../../deployment/health-checks.md).

### `docs`

Документация API: страница `/docs` и описание `/docs/openapi.json`. Строится
сама по контроллерам. По умолчанию есть только при разработке; на сервере её
включают явно:

```ts
@App({
  modules: [AppModule],
  http: {
    docs: {
      path: "/api-docs",       // вместо /docs
      title: "Задачи API",
      version: "1.2.0",
    },
  },
})
```

```text
GET /api-docs              → 200 (страница документации)
GET /api-docs/openapi.json → 200 {"openapi":"3.1.0","info":{"title":"Задачи API","version":"1.2.0",...},...}
GET /docs                  → 404
```

`docs: true` — включить с путями по умолчанию и в production, `docs: false` —
выключить везде.

### `middleware`

Свой код, который выполняется вокруг каждого запроса: замерить время,
добавить заголовок, записать что-то в журнал. Например, заголовок со
временем ответа:

```ts
import type { HttpMiddleware } from "bazis/core/http";

const requestTimer: HttpMiddleware = async (ctx, next) => {
  const started = performance.now();
  await next();                                   // здесь выполняется сам запрос
  ctx.response.headers.set("x-response-time", `${(performance.now() - started).toFixed(1)}ms`);
};

@App({
  modules: [AppModule],
  http: { middleware: [requestTimer] },
})
```

```text
GET /api/tasks → 200
x-response-time: 1.5ms
```

Подробно — в [Middleware](../../module/controllers/middleware.md).

### `accessLog`

Строка в журнале на каждый запрос: метод, путь, статус, время, адрес
клиента. Частые проверки здоровья можно не записывать:

```ts
@App({
  modules: [AppModule],
  http: {
    health: { path: "/healthz" },
    accessLog: {
      skip: (ctx) => new URL(ctx.request.url).pathname === "/healthz",
    },
  },
})
```

```text
info: GET /api/tasks 200 1.7ms {"method":"GET","path":"/api/tasks","status":200,"durationMs":1.68,"clientIp":"127.0.0.1"}
```

`accessLog: true` — записывать все запросы.

### `cors`

Какие сайты могут обращаться к API из браузера. Нужно, когда фронтенд и API
живут на разных доменах:

```ts
@App({
  modules: [AppModule],
  http: {
    cors: {
      origin: ["https://app.example.com", "https://admin.example.com"],
      credentials: true,                    // браузер отправляет куки
      exposedHeaders: ["x-response-time"],  // заголовки, которые увидит JavaScript
      maxAgeSeconds: 600,                   // браузер 10 минут не переспрашивает
    },
  },
})
```

```text
GET /api/tasks  (Origin: https://admin.example.com) → 200
Access-Control-Allow-Origin: https://admin.example.com
Access-Control-Allow-Credentials: true
Access-Control-Expose-Headers: x-response-time

OPTIONS /api/tasks  (Origin: https://app.example.com) → 204
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD
Access-Control-Max-Age: 600
```

На запросы `OPTIONS` от браузера bazis отвечает сам. С `credentials: true`
список сайтов обязателен: `"*"` вместе с куками приложение не примет и не
запустится.

### `securityHeaders`

Заголовки, которые защищают от типичных атак в браузере. Включены по
умолчанию. Для сайта на HTTPS добавляют HSTS и политику загрузки ресурсов:

```ts
@App({
  modules: [AppModule],
  http: {
    securityHeaders: {
      hsts: { maxAgeSeconds: 31_536_000, includeSubDomains: true }, // только HTTPS, год
      contentSecurityPolicy: "default-src 'self'",                   // ресурсы только со своего домена
      frameOptions: "SAMEORIGIN",                                    // в iframe — только у себя
    },
  },
})
```

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
X-Frame-Options: SAMEORIGIN
```

`securityHeaders: false` выключает их совсем, например если их уже ставит
nginx.

### `maxBodyBytes`

Наибольший размер тела запроса. Запрос больше получает `413`, и приложение
даже не читает его целиком. По умолчанию 1 МиБ; для загрузки файлов предел
поднимают:

```ts
@App({
  modules: [AppModule],
  http: { maxBodyBytes: 20 * 1024 * 1024 },   // 20 МиБ
})
```

```text
POST /api/upload  (тело больше предела) → 413 {"error":"Payload Too Large","details":{"maxBytes":20971520}}
```

### `exposeErrorDetails`

Показывать ли текст и стек ошибки в ответе `500`. При разработке это удобно,
на сервере опасно, поэтому вне production включено, а в production
выключено. Явно задают редко, например чтобы видеть ошибки на тестовом
стенде:

```ts
@App({
  modules: [AppModule],
  http: { exposeErrorDetails: process.env.STAGE === "staging" },
})
```

```text
GET /api/report → 500 {"error":"Internal Server Error","message":"db down","stack":"Error: db down\n    at ..."}
```

Секреты в тексте и стеке скрываются так же, как в журнале.

### `errorHandler`

Что делать с ошибками, которые код не обработал: отправить в трекер, выбрать
свой код ответа для своих ошибок.

```ts
class PaymentDeclinedError extends Error {}

@App({
  modules: [AppModule],
  http: {
    errorHandler: {
      // своя ошибка → свой код ответа вместо 500
      status: (error) => (error instanceof PaymentDeclinedError ? 402 : undefined),
      // всё неожиданное — ещё и в трекер
      onUnexpectedError: (ctx, error) => tracker.capture(error, { path: ctx.request.url }),
    },
  },
})
```

```text
GET /api/pay  (бросает PaymentDeclinedError) → 402 {"error":"Client Error"}
GET /api/report  (бросает Error)             → 500, ошибка в журнале и в трекере
```

Ошибка с кодом `4xx` считается ошибкой клиента: в журнал и трекер она не
попадает. Подробно — в [Обработке ошибок](../../module/controllers/errors.md).

### `authorize`

Проверка, которая выполняется на каждом маршруте. Так API закрыто по
умолчанию: открытые маршруты помечают явно.

```ts
import { signedIn } from "./auth/checks";

@App({
  modules: [AppModule],
  http: { authorize: signedIn },
})

@Controller("public")
@AllowAnonymous()          // этот контроллер открыт всем
export class PublicController { /* … */ }
```

```text
GET /api/tasks              → 403
GET /api/tasks  (с токеном) → 200
GET /api/public             → 200
GET /health                 → 200   // /health и документация всегда открыты
```

Как написать `signedIn` — в [Авторизации](../../module/controllers/authorization.md#закрыто-по-умолчанию).

### `versioning`

Откуда брать версию API, если у контроллеров есть `@ApiVersion`. По
умолчанию версия — часть пути: `/v1/reports`. Можно брать её из заголовка:

```ts
@App({
  modules: [AppModule],
  http: {
    versioning: { source: "header", headerName: "x-api-version", defaultVersion: "2" },
  },
})
```

```text
GET /reports                        → 200 {"version":2}   // версия по умолчанию
GET /reports  (x-api-version: 1)    → 200 {"version":1}
GET /reports  (x-api-version: 7)    → 400 {"error":"Unsupported API version","details":{"supported":["1","2"]}}
```

Подробно — в [Версионировании API](../../module/controllers/versioning.md).

### `idleTimeoutSeconds`

Через сколько секунд простоя закрыть соединение клиента, от 0 до 255. По
умолчанию 10 секунд (так решает Bun). Поднимают, когда соединение подолгу
молчит, например при длинных ответах по частям:

```ts
@App({
  modules: [AppModule],
  http: { idleTimeoutSeconds: 120 },
})
```

### `trustedProxies`

Когда перед приложением стоит nginx или балансировщик, все запросы приходят
с его адреса, а адрес посетителя лежит в заголовке `X-Forwarded-For`.
`trustedProxies` говорит, каким прокси верить:

```ts
@App({
  modules: [AppModule],
  http: { trustedProxies: ["127.0.0.1", "10.0.0.0/8"] },   // nginx рядом и внутренняя сеть
})
```

```text
GET /api/public  (X-Forwarded-For: 203.0.113.7, от nginx)
info: GET /api/public 200 0.2ms {"method":"GET","path":"/api/public","status":200,"durationMs":0.2,"clientIp":"203.0.113.7"}
```

Теперь `ctx.clientIp` — адрес посетителя. Подделать его, обратившись к
приложению напрямую, нельзя: заголовку верят, только если запрос пришёл с
перечисленного адреса.

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
