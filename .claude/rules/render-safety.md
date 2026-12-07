---
description: Безопасность рендера в трёх моментах — сборка (build-time значения, штамповка, без секретов в клиенте), запрос (только служебные prerender=false с записью в rendering.md и Cache-Control), остров (0 JS вне реестра ISLANDS) и канон astro.config.ts с единой CSP.
paths: ["src/pages/**", "src/app/**", "src/**/api/**", "public/**", "astro.config.ts"]
---

# Безопасность рендера (`render-safety`)

Код исполняется в одном из трёх моментов: **сборка** (`astro build`), **запрос** (on-demand маршруты
и middleware) или **остров** (клиентский `<script>`). Полная карта маршрутов и кеш-заголовков —
`docs/reference/rendering.md`.

## 1. Сборка (`prerender`, по умолчанию)

- Frontmatter выполняется один раз при сборке без живого запроса: `Astro.request.headers`,
  `Astro.url.search`, `Astro.cookies` и `Astro.clientAddress` в prerender-маршрутах не используются.
- Секреты и `process.env` не попадают в HTML и клиентский бандл (чтение среды в `.astro` и вне
  `shared/config` блокирует ESLint). В разметку уходит только origin через `absoluteUrl()` (на сборке
  — плейсхолдер `https://__site_origin__`, поэтому `Astro.site`, `astro:i18n` и предсжатие HTML в
  `.br`/`.gz` не применяются).
- В `public/` лежат только обычные файлы без симлинков наружу; лишние HTTP-методы отсекает edge.

## 2. Запрос (`export const prerender = false`)

- Разрешён только служебным маршрутам (`404`, `healthz`, `robots.txt`, `[key].txt`, `api/*`) со
  строкой в `docs/reference/rendering.md` (проверяет `check:content`) и явным `Cache-Control`
  (`no-cache` по умолчанию от `app/middleware`, `private, no-store` для персональных ответов).
- Мутабельное состояние на уровне модуля (кеши, счётчики) без специального решения проекта запрещено.
- Логи пишутся только через `log()` (`shared/observability`, порог `LOG_LEVEL`, `no-console` в
  ESLint) одной JSON-строкой без PII, cookie, query и тел запросов.
- Нормализацию URL (`301`), переезды из `content/redirects.yaml` и staging-заголовок `X-Robots-Tag`
  на все ответы выполняет обёртка `docker/server.mjs` до статик-хендлера.

## 3. Остров (клиент) и канон `astro.config.ts`

- Без записи в `ISLANDS` (`shared/config/islands.ts`) клиентского JS нет; `server:defer` для
  индексируемого контента и `<ClientRouter/>` не используются. Данные острову передаются через
  `data-*`, выбор темы и движения читается только на клиенте из `localStorage`.
- **`astro.config.ts`**: `output: 'static'`, `build.format: 'directory'`, `trailingSlash` из
  `TRAILING_SLASH` (`shared/redirects/table.ts`), `session: false`, `prefetch: false`,
  `experimentalDisableStreaming: true`, `markdown.syntaxHighlight: false`, локальный Fonts API по
  `src/app/styles/fonts.ts`, `image` без `responsiveStyles`/`layout`, `vite.build.assetsInlineLimit: 0`
  (скрипты и стили всегда отдельные файлы), `security.checkOrigin: false` и `bodySizeLimit: 1 МБ`.
- **Vite-плагины и интеграции**: `yaml-modules` (компилирует YAML и изолирует данные страницы в
  `virtual:strategy/<id>` и `virtual:strategy/consent/<id>`, чтобы on-demand бандл не тянул весь
  снимок), `slot-sizes` (`virtual:slot-sizes`), `wrapper-entries` (`dist/server/runtime-config.mjs`
  и `dist/server/redirects.mjs` для `docker/*`), `closed-image-endpoint` (`/_image` → `404` на
  сборке) и `sitemap-from-build` (`dist/client/sitemap.xml`).
- **Единая CSP**: формируется `contentSecurityPolicy()` (`scripts/lib/site-policy.mjs`) с
  `staticHeaders: true` (`dist/_headers.json`). Так как статик-хендлер сопоставляет путь по
  подстроке, CSP у всех prerendered-страниц единая — инлайн-стили в разметке и теле записей запрещены.
