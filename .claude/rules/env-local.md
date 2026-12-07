---
description: env Node-процесса, штамповка SITE_URL из плейсхолдера origin, разделение runtime env и публичных идентификаторов site.ts, защита секретов и логов.
paths: [".env*", "src/shared/config/**", "docker/**", "astro.config.ts", "e2e/playwright.config.ts", "e2e/serve.mjs"]
---

# Окружение и секреты (`env-local`)

## Только runtime-конфигурация

- Все параметры среды читаются в Node-процессе через `getRuntimeConfig()` (`shared/config/runtime.ts`,
  Zod-схема по `process.env`, пустая строка равна дефолту, невалидный формат роняет старт).
  `import.meta.env.*` / `VITE_*` для конфигурации сред запрещены ESLint (разрешён только
  `import.meta.env.DEV` для черновиков в `astro dev`).
- Каждый новый runtime-ключ синхронно вносится в три места: `src/shared/config/runtime.ts`,
  `.env.example` и таблицу `docs/reference/deployment.md`.

## `SITE_URL` и штамповка одного образа

- Сборка печёт плейсхолдер `https://__site_origin__` (`astro.config.ts`, без предсжатия HTML в
  `.br`/`.gz`). При старте контейнера `docker/entrypoint.sh` вызывает `docker/stamp.mjs`: валидирует
  весь env через `loadServerConfig` (`dist/server/runtime-config.mjs`), заменяет плейсхолдер на
  `SITE_URL` строковой операцией (без `sed`/RegExp) во всех `dist/client/**/*.{html,xml,txt}`,
  восстанавливает исходный `mtime` файлов сборки и проверяет отсутствие остатков плейсхолдера.
- Контейнер обязан иметь право записи в `/app/dist/client` (без `read_only: true` и пустого bind-тома).
- `SITE_URL` — строго origin (`http(s)://host[:port]` в нижнем регистре, IDN в punycode, без пути,
  query, userinfo и пробелов). Без валидного `SITE_URL` ни `stamp.mjs`, ни `docker/server.mjs` не
  стартуют. Абсолютные URL строятся только через `absoluteUrl()` (`shared/seo`), не через `Astro.site`.

## Что попадает в HTML и где живут секреты

- Из runtime env в HTML попадает только `SITE_URL` через `absoluteUrl()`. Публичные идентификаторы
  сборки (`METRIKA_ID`, `SITE_VERIFICATION`, `AI_BOTS_POLICY`, `CLEAN_PARAMS`) задаются полями типа
  `string` в `src/shared/config/site.ts`, чтобы присутствовать на prerender-сборке без env.
  `INDEXNOW_KEY` и `ROBOTS_POLICY` читаются только on-demand маршрутами.
- Файлы `.env*` (кроме `.env.example`) игнорируются git и закрыты в `permissions.deny`; секреты
  (`SMTP_URL`, `FORM_BACKEND_URL`) передаются только в окружение контейнера.
- Запрещено читать `process.env` в `src/` мимо `shared/config` и логировать env, PII, cookie, query
  или тела запросов (в лог пишет только `log()` из `shared/observability`).
