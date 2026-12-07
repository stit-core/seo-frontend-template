---
description: Тестовый конвейер — проекты Vitest (dom и astro Container API), локали, E2E на prod-сборке (test:http и test:e2e), верификация живого рантайма и чистоты логов, храповик покрытия и состав гейта pnpm check.
paths: ["src/**/*.test.ts", "e2e/**", "vitest.config.ts", "src/shared/lib/testing/**", "package.json", ".gate-fixtures/**"]
---

# Тесты и гейт

## Слои и проекты Vitest

- Запускаются все `src/**/*.{test,spec}.{ts,mts}`; `.only` запрещён (`allowOnly: false`). Точечный
  прогон — `pnpm vitest run <путь>` (`pnpm test <путь>` упадёт на порогах полного покрытия).
- **Unit (`<name>.test.ts`)** — проект `dom` (`happy-dom`), рядом с модулем. Бюджеты и схемы
  проверяются граничными литералами, а не константами тестируемого модуля.
- **Компоненты (`<name>.astro.test.ts`)** — проект `astro` (node, Container API), рядом с файлом.
  Разметка разбирается через `parseHtml` и `headTags()` из `@/shared/lib/testing` (не подстроками
  тегов, так как dev-режим добавляет `data-astro-source-*`), доступность — `expectNoA11yViolations`
  (axe-core без `region`). Пропсы — плоские фикстуры без `astro:content`.
- **Запросы коллекций (`entities/*/api/queries.test.ts`)** — `vi.mock('astro:content')` через
  `vi.hoisted` до импорта; фильтр черновиков, локали и `translationKey` проверяются при
  `DEV = false | true`.
- **Серверные (`<name>.server.test.ts`)** — проект `astro` (`Request`/`Response`); процессы
  `docker/*` запускаются с жёстким таймаутом и гашением. Временные мини-сборки с симлинком на
  `node_modules` создаются внутри `.vitest/` репозитория на той же ФС (чтобы `rename` ассетов Astro
  не падал с `EXDEV` при `/tmp` на `tmpfs`) и гарантированно удаляются в `afterAll`.
- **Маршруты и страницы (`src/pages/_tests/`)** — endpoints вызываются напрямую, страницы рендерит
  Container API (`partial: false` или `renderToResponse`) на `fixtures.ts` при `DEV = false`. Логика
  выносится в `.ts`-модель рядом с разметкой (`_blog/models.ts`) под unit-тест.

### Локали

Тесты на данных сайта опираются на `DEFAULT_LOCALE`, `SUPPORTED_LOCALES`, `pageLocales`, `t()` и
`formatDate()` без зашитых кодов локалей. Механика i18n проверяется на фикстурах
`@/shared/lib/testing` (`withTestLocales`, `withTestSite`, `TEST_LOCALES`, `testLocale()`; фильтр
других локалей типизируется `(other): boolean => …`, чтобы при одной локали тип не сузился до
`never`).

## Верификация живого рантайма, граничных режимов и логов

- **Реальный процесс вместо догадок (`e2e/playwright.config.ts`).** `e2e/serve.mjs` поднимает копию
  `dist/` со штамповкой `docker/entrypoint.sh` и обёрткой `docker/server.mjs` на свободных портах
  (`reuseExistingServer: false`, готовность по `/healthz`), заявки уходят в локальный
  `e2e/form-stub.mjs`, цели выводятся динамически из сборки (`e2e/site.ts`):
  - **HTTP (`pnpm test:http`, `e2e/http/`, в `pnpm check`)** — без браузера, профили прод и
    `staging` (`ROBOTS_POLICY=noindex`): статусы, кеш, CSP из `dist/_headers.json`, штамповка
    `SITE_URL`, единый ответ под UA всех ботов `crawlers.yaml`, `robots.txt`, `sitemap.xml`, фиды,
    редиректы и PRG форм.
  - **Браузер (`pnpm test:e2e`, `e2e/browser/`, шаг `/release`)** — Chromium (`browser`, `phone`) и
    WebKit (`webkit`): axe (WCAG 2.2 AA) в обеих темах, вёрстка на 320 px и зуме 200 %, цели касания
    ≥ 44 px, `forced-colors`, переходы, петли, тема, согласие со счётчиком, форма без JS и 0 ошибок
    CSP в консоли; кадры шаблонов — `test-results/frames/<профиль>/`.
- **Граничные режимы и чистота логов.** Проверяются холодный старт и fail-fast без `SITE_URL` / на
  невалидном env, сохранение `mtime` при повторной штамповке, неканонические URL, `%2F` и `TRACE`,
  пустые/враждебные поля и сбой канала формы, дренаж по `SIGTERM` и отсутствие тихих `WARN`,
  `ERROR` и утечек PII в JSON-логах. Все временные папки, контейнеры и процессы убираются за собой.

## Покрытие

`pnpm test` измеряет `src/**/*.{ts,astro}` (исключения в `vitest.config.ts` — только тонкие связки с
причиной). Пороги по `statements`, `branches`, `functions`, `lines` работают как храповик: факт
округляется вниз, потолок 99 %, пол 90 %, цель 95 %. При росте покрытия или обновлении стека пороги
обновляются тем же коммитом; каждый артефакт `/scaffold` обязан приходить со своими тестами.

## Gate

`pnpm check` выполняет шаги строго по порядку до первой ошибки (`package.json#scripts.check`):

| шаг | что держит |
|---|---|
| `plan:check` | формат активных планов и бэклога в `.claude/plans/` |
| `check:prose` | ссылки в прозе, `/<lang>` в путях шаблона, маркеры конфликта, `.template/*`, тег канона |
| `check:identity` | лицо шаблона: на каноне — свежее, в собственных файлах форка — отсутствует |
| `check:stack` | `docs/stack/<kind>.md` по формам `_templates/<kind>.md` (у `stable` — без заглушек) |
| `typecheck` | `astro sync` + `astro-check` (`astro/tsconfigs/strictest`) |
| `lint` | Biome + ESLint (`--max-warnings 0`): границы FSD, канон UI, запрет литералов текста, a11y |
| `format:check` | Biome + Prettier для `src/**/*.astro` |
| `test` | Vitest (`astro` + `dom`) с порогами покрытия |
| `steiger` | структура FSD: public API, сегменты, имена |
| `check:gate` | негативные фикстуры `.gate-fixtures/` дают точные ошибки из `expected.json` |
| `check:content` | схемы и даты `.md`, отсутствие скрытой разметки, переводы, ссылки, `content/redirects.yaml`, карта on-demand маршрутов |
| `build` | `astro build` с плейсхолдером `https://__site_origin__` |
| `check:links` | целостность и каноническая форма всех внутренних ссылок в `dist/client` |
| `seo:check` | `<head>`, сниппеты, canonical, hreflang, OG, JSON-LD по планам и `head-kit`, `sitemap.xml`, бюджеты `ISLANDS`, медиа, шрифты, чистота серверного бандла и `dependencies` |
| `size` | brotli-бюджеты `.size-limit.cjs` (CSS, HTML, шрифты ДС, серверный бандл) |
| `test:http` | HTTP-набор Playwright на запущенной prod-сборке (прод и staging) |

`pnpm test:e2e` требует браузеры Playwright и запускается обязательным шагом в `/release`.

## Что не делаем

- ❌ `vitest-axe` (свой хелпер на `axe-core`) и `vitest-browser-astro`
- ❌ Импорты соседних слайсов мимо public API в тестах
- ❌ Snapshot-тесты HTML/CSS страниц — раскладку проверяет браузерный E2E фактами геометрии
