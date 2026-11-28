# language и messages — язык ответов

**Значение:** `language` — `"ru"` или `"en"`, для нескольких языков `{ default: "ru", supported: ["ru", "en"] }`; `messages` — объект «ключ — текст»  
**Если не указать:** тексты фреймворка на английском

Это тексты, которые пишет сам фреймворк: «Не найдено», «Доступ запрещён»,
ошибки проверки данных. Тексты, которые вы передаёте в ошибку сами, не
меняются.

```ts
@App({ modules: [AppModule], language: "ru", http: {} })
```

```text
GET /tasks  → 404 {"error":"Не найдено"}       // без language: {"error":"Not Found"}
```

Несколько языков — по заголовку `Accept-Language` запроса:

```ts
@App({ modules: [AppModule], language: { default: "ru", supported: ["ru", "en"] }, http: {} })
```

Свои тексты вместо стандартных:

```ts
@App({
  modules: [AppModule],
  language: "ru",
  messages: { notFound: "Нет такой страницы" },
  http: {},
})
```

Список ключей — в [Русской локализации](../../recipes/russian.md).

## Дальше

- [Настройки приложения](README.md) — все поля `@App`
