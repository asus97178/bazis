# Редкие поля

Эти поля нужны немногим приложениям: WebSocket, свой журнал или источники
настроек, своя проверка данных запросов. Если ничего из этого не нужно,
пропустите страницу.

## `websocket`

**Значение:** объект с опциями  
**Если не указать:** WebSocket работает с настройками по умолчанию: без
проверки входа, состояние в памяти одного процесса

Сам WebSocket включается не этим полем, а модулем: как только в модуле есть
`gateways`, приложение принимает подключения. Поле `websocket` нужно, когда
WebSocket уже есть (чат, уведомления в браузере) и надо:

- пускать только вошедших пользователей;
- разрешить подключения из браузера только с вашего сайта;
- запустить несколько экземпляров приложения, чтобы сообщение из одного
  доходило до клиентов, подключённых к другому.

```ts
import { IRedis } from "bazis/core/infra";
import { RedisWebSocketAdapter } from "bazis/core/websocket";

@App({
  modules: [AppModule],
  infra: AppInfra,
  http: {},
  websocket: {
    cors: { origins: ["https://app.example.com"] },  // подключаться только с этого сайта
    adapter: (services) => new RedisWebSocketAdapter(services.resolve(IRedis)), // общие комнаты через Redis
  },
})
```

| Опция | Зачем |
| --- | --- |
| `authenticator` | Проверяет токен при подключении и определяет пользователя |
| `requireAuth` | `true` — подключение без пользователя отклоняется |
| `cors.origins` | С каких сайтов можно подключаться из браузера |
| `adapter` | Где хранить комнаты и сессии: по умолчанию в памяти, для нескольких экземпляров — Redis |

Проверка входа с примером — в [WebSocket](../../module/websocket.md#вход).

## `configure`

**Значение:** функция, которая получает ядро и меняет его: `(kernel) => kernel.…`  
**Если не указать:** журнал пишется в консоль строками, настройки берутся
из переменных окружения

Нужна в двух случаях.

**Свой журнал.** Например, писать только `info` и выше и подписывать строки
именем приложения:

```ts
import { ConsoleLogger } from "bazis/core/kernel";

@App({
  modules: [AppModule],
  http: {},
  configure: (kernel) => kernel.useLogger(new ConsoleLogger({ minLevel: "info", name: "shop" })),
})
```

```text
[shop] info: payment accepted {"amount":5}
```

Журнал в JSON для сборщика логов — в [Журнале](../../deployment/logging.md).

**Настройки из файла.** Например, часть настроек лежит в `config.json`, а
переменные окружения их перекрывают:

```ts
import { envSource, jsonFileSource } from "bazis/core/kernel";

@App({
  modules: [AppModule],
  http: {},
  configure: (kernel) => kernel
    .addConfigSource(jsonFileSource("config.json", { optional: true }))
    .addConfigSource(envSource()),
})
```

Источники читаются по порядку, следующий перекрывает предыдущий. Подробно —
в [Конфигурации](../../module/config/configuration.md).

## `validator`

**Значение:** объект с методом `validate`  
**Если не указать:** данные запросов проверяет встроенная проверка по
правилам моделей (`@Required`, `@MaxLength` и т. п.)

Нужен редко: когда правила проверки уже написаны на другой библиотеке и
переписывать их не хочется. Свой валидатор полностью заменяет встроенный:
правила `@Required` и другие перестают работать.

```ts
import type { ModelValidator } from "bazis/core/http";

const myValidator: ModelValidator = {
  validate(model) {
    const errors = [];
    if ("email" in model && !String(model.email).includes("@")) {
      errors.push({ property: "email", message: "Неверный адрес почты" });
    }
    return { isValid: errors.length === 0, errors };
  },
};

@App({ modules: [AppModule], http: {}, validator: myValidator })
```

Вернули ошибки — клиент получает `400` со списком ошибок, как и при
встроенной проверке. Проверку типов (число, строка, лишние поля) bazis
по-прежнему делает сам.

## `ui`

Генерируемый интерфейс по описаниям в модулях (`uiProfiles`). Пока в
разработке: поле есть, но рендерера интерфейса ещё нет, поэтому в
приложениях его не используют. Опишем, когда рендерер выйдет.

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
