# cache — кэш

**Значение:** `memory()` или `memory({ ...опции })` из `bazis/core/cache`  
**Если не указать:** кэша нет, `@Cacheable` и `@OutputCache` не работают

```ts
import { memory } from "bazis/core/cache";

@App({ modules: [AppModule], cache: memory({ maxEntries: 1000 }), http: {} })
export class Application {}
```

После этого сервисы получают `ICache`, работают `@Cacheable` и
`@OutputCache`, а в `/health` появляется проверка `cache:memory`. Кэш в Redis
подключается через `infra` — см. [Кэширование](../../infra/caching.md).

| Опция `memory` | По умолчанию | Что задаёт |
| --- | --- | --- |
| `maxEntries` | Без предела | Сколько записей хранить; при переполнении вытесняется самая старая по обращению |
| `defaultTtlSeconds` | Без срока | Срок жизни записи, если он не указан при записи |
| `policies` | — | Именованные правила для `@Cacheable({ policy })` и `@OutputCache({ policy })` |

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
