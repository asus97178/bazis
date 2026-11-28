# config — свои настройки

**Значение:** результат `defineConfig(...)` или список таких: `[brandConfig, featureConfig]`  
**Если не указать:** своих настроек нет; настройки модулей и `infra` работают как обычно

Сюда кладут настройки, которые не принадлежат ни одному модулю:

```ts
import { defineConfig } from "bazis/core/kernel";

export const brandConfig = defineConfig("brand", {
  default: { title: "Задачи", supportEmail: "help@example.com" },
});

@App({ modules: [AppModule], config: brandConfig, http: {} })
export class Application {}
```

Значения меняются переменными окружения (`BAZIS_BRAND__TITLE=Проекты`) и
проверяются при запуске. Подробно — в [Конфигурации](../../module/config/configuration.md).

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
