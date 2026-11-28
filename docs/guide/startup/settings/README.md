# Настройки приложения

`@App` принимает объект с полями. Обязательное поле одно: `modules`. Каждое
из остальных что-то включает или настраивает: HTTP-сервер, кэш, язык ответов.
Не указали поле — этого просто нет или работает значение по умолчанию.

Как приложение запускается и останавливается — в статье
[«Приложение»](../application.md).

## Поля `@App`

У каждого поля своя страница: какое значение оно принимает, что будет без
него, пример и опции.

| Поле | Что включает |
| --- | --- |
| [`modules`](modules.md) | Модули приложения. Обязательное |
| [`http`](http.md) | HTTP-сервер |
| [`grpc`](grpc.md) | gRPC-сервер |
| [`infra`](infra.md) | Подключения к базе данных, Redis и т. п. |
| [`cache`](cache.md) | Кэш в памяти |
| [`config`](config.md) | Свои настройки приложения |
| [`language` и `messages`](language.md) | Язык и тексты ответов фреймворка |
| [`kernel`](kernel.md) | Окружение, сроки запуска и остановки |
| [Редкие поля](rare.md) | `websocket`, `configure`, `validator`, `ui` |

## Пример: всё вместе

Так может выглядеть `App.ts` живого сервиса: API под `/api`, вход по токену,
фронтенд на другом домене, nginx впереди.

```ts
// src/app/App.ts
import { App } from "bazis/core/app";
import { memory } from "bazis/core/cache";
import { AppModule } from "./modules/App.module";
import { AppInfra } from "./infra/App.infra";
import { signedIn } from "./auth/checks";

@App({
  modules: [AppModule],
  infra: AppInfra,                        // база данных
  cache: memory({ maxEntries: 1000 }),    // кэш в памяти
  language: "ru",                         // ответы фреймворка по-русски
  http: {
    prefix: "api",                        // маршруты: /api/tasks, /api/projects
    health: true,                         // GET /health для Docker и Kubernetes
    authorize: signedIn,                  // все маршруты — только с токеном
    cors: { origin: "https://app.example.com" }, // фронтенд на своём домене
    trustedProxies: ["127.0.0.1"],        // адрес клиента — от nginx
  },
  kernel: { shutdownTimeoutMs: 30_000 },  // 30 секунд на остановку
})
export class Application {}
```

Что получилось:

```text
GET /api/tasks                → 403 {"error":"Доступ запрещён"}
GET /api/tasks  (с токеном)   → 200 [...]
GET /tasks                    → 404 {"error":"Не найдено"}
GET /health                   → 200 {"healthy":true,"checks":[{"name":"cache:memory","healthy":true,...}]}
```

Обязательна здесь только строка `modules`, остальные можно убрать.

## Дальше

- [Приложение](../application.md) — запуск и остановка
- [Жизненный цикл](../lifecycle.md) — фоновые службы и хуки
- [Конфигурация](../../module/config/configuration.md)
