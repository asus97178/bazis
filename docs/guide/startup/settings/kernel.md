# kernel — ядро

**Значение:** объект с опциями: `{ shutdownTimeoutMs: 30_000 }`  
**Если не указать:** работают значения по умолчанию из таблицы

```ts
@App({
  modules: [AppModule],
  http: {},
  kernel: { shutdownTimeoutMs: 30_000, startupTimeoutMs: 60_000 },
})
```

Так дают больше времени долгим запросам при остановке (например, выгрузке
отчёта) и медленной базе при запуске. Kubernetes по умолчанию ждёт 30 секунд,
прежде чем убить процесс, поэтому больше 30 секунд на остановку ставить
смысла нет без `terminationGracePeriodSeconds`.

## Опции `kernel`

| Опция | По умолчанию | Что задаёт |
| --- | --- | --- |
| `environment` | `BAZIS_ENV`, иначе `NODE_ENV`, иначе `production` | Окружение: `"development"`, `"test"` или `"production"` |
| `debug` | Везде, кроме production | Режим отладки: `true` или `false` |
| `shutdownTimeoutMs` | `10000` | Время на плавную остановку; `0` — без предела |
| `startupTimeoutMs` | `30000` | Время на весь запуск; `0` — без предела |
| `signals` | `["SIGINT", "SIGTERM"]` | По каким сигналам останавливаться; например, добавить `"SIGHUP"` |
| `unhandledErrorPolicy` | `"shutdown"` | Что делать с необработанной ошибкой: `"shutdown"` — записать в журнал и остановиться с кодом 1; `"none"` — ничего не делать |
| `startupReport` | `true` | Строки `bazis started` (с адресом в `listening`) и `bazis stopped` в журнале, в любом окружении |

Окружение не задано — значит, production. Забытая переменная на сервере не
включит режим разработки с подробными ошибками. `bazis dev` запускает
приложение в `development`, `bazis test` — в `test`.

## Остановить из кода

Сервис `ApplicationLifetime` останавливает приложение так же аккуратно, как
сигнал:

```ts
import { ApplicationLifetime } from "bazis/core/kernel";

export class MaintenanceService {
  constructor(private readonly lifetime: ApplicationLifetime) {}

  shutdownForUpdate() {
    this.lifetime.stop(3); // процесс завершится с кодом 3
  }
}
```

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
