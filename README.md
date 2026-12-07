# seo-frontend-template

[![License](https://img.shields.io/badge/license-Apache--2.0-2563eb)](LICENSE)
[![Часть stit-core](https://img.shields.io/badge/stit--core-открытые_шаблоны-6366f1)](https://github.com/stit-core)
[![Version](https://img.shields.io/badge/version-0.2.0-0ea5e9)](.template/version)
[![Astro](https://img.shields.io/badge/Astro_7-static--first_%2B_SSR-ff5d01)](#что-внутри)
[![Agents](https://img.shields.io/badge/Claude_Code_%7C_Codex_%7C_Antigravity-FSD_%2B_SEO--гейт-22c55e)](#что-внутри)

Шаблон индексируемого сайта и лендинга стандарта `stit-core` (`web-kind: site | landing`, static-first с точечным SSR): Astro 7.3 с Node-адаптером, TypeScript 6 (`strictest`), Tailwind v4 на собственном токен-слое дизайн-системы, Feature-Sliced Design под линтером внутри `src/`, 0 JS вне реестра островов и один переносимый Docker-образ на все среды со штамповкой `SITE_URL` при старте. ИИ-агенты (`Claude Code, Codex, Antigravity`) развивают форк `<org>/site` через обвязку скиллов и правил, строгий гейт `pnpm check`, дотошную проверку живого HTTP-рантайма и чистую архитектуру без хвостов.

> Разработка ведётся в приватном Gitea (`git.stit.tech/stit-core/seo-frontend-template`), публичное зеркало — [github.com/stit-core/seo-frontend-template](https://github.com/stit-core/seo-frontend-template). Сводная карта стандарта — в профиле [stit-core](https://github.com/stit-core), кабинет за логином (`web-kind: app`) — в соседнем шаблоне [`spa-frontend-template`](https://github.com/stit-core/spa-frontend-template).

## Место в проекте и процесс

Проект стандарта `stit-core` живёт в единой папке `~/git/<org>/`, развёрнутой из шаблона корня [`harness-template`](https://github.com/stit-core/harness-template): все репозитории организации лежат внутри вложенными папками, а работа ведётся из корня одной сессией агента по карте `CLAUDE.md` (`AGENTS.md -> CLAUDE.md`). До написания кода продукт, дизайн-система, слой страницы сайта, макеты и домены проектируются в `strategy/` (форк [`business-strategy-template`](https://github.com/stit-core/business-strategy-template)), а выкатка и сквозные программы ведутся через хаб `infra/` (форк [`project-infra-template-compose`](https://github.com/stit-core/project-infra-template-compose)).

```text
~/git/<org>/                  ← корень проекта (<org>/harness): CLAUDE.md, AGENTS.md, .claude/, .agents/, local/
├─ strategy/                  ← business-strategy-template: design-time источник истины до кода
├─ infra/                     ← project-infra-template-compose: хаб программ, выкатка (make bump) и приёмка
├─ site/     ← вы здесь       ← seo-frontend-template: индексируемый сайт и лендинги на ${DOMAIN}
├─ frontend/ · backend/       ← spa-frontend-template (app.${DOMAIN}) · go-backend-template (API)
└─ <bot>/ · mobile/           ← telegram-bot-template · mobile-template
```

Форк `<org>/site` читает из `../strategy` артефакты поверхности сайта или лендинга: слой страницы `site/<surface>/` (`site-brief.yaml`, `site-map.yaml`, планы секций `plans/<page>.yaml`, тексты и мета `copy/<page>*.yaml`), факты с машинно-читаемыми реквизитами `facts*.yaml`, голос продукта `voice*.yaml`, пакет дизайна `design/` с манифестом готовности `design/<surface>/ready.yaml` и каталоги базы `kb/site/` (`strategy` не строит `fsd/<surface>/` для сайтов — FSD используется внутри `src/` для организации кода Astro). Сборка опирается на локальный снимок `./strategy/`, поэтому Docker-образ воспроизводим автономно. Выпуск завершается публикацией образа в реестр и блоком `=== INFRA HANDOFF ===` в `/release`; выкатка на VPS выполняется только через хаб `infra/` (`make bump SVC=site TAG=vX.Y.Z`, приёмка `make accept SVC=site` и контроль `make logs SVC=site`).

Соседние репозитории экосистемы `stit-core`:
- **Канон и управление:** справочники [`project-root.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/project-root.md) и [`ecosystem.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/ecosystem.md), корень [`harness-template`](https://github.com/stit-core/harness-template), стратегия [`business-strategy-template`](https://github.com/stit-core/business-strategy-template) и инфраструктурный хаб [`project-infra-template-compose`](https://github.com/stit-core/project-infra-template-compose).
- **Сервисы и поверхности:** [`go-backend-template`](https://github.com/stit-core/go-backend-template), [`spa-frontend-template`](https://github.com/stit-core/spa-frontend-template), [`telegram-bot-template`](https://github.com/stit-core/telegram-bot-template), [`mobile-template`](https://github.com/stit-core/mobile-template).
- **Инфраструктурные киты и живое приложение:** библиотеки [`golibinfra`](https://github.com/stit-core/golibinfra) и [`pylibinfra`](https://github.com/stit-core/pylibinfra), эталонное приложение методов — [`stit-core-app`](https://github.com/stit-core-app).

## Что внутри

```text
strategy/                 локальный снимок слоя страницы (site/<surface>/), фактов facts*.yaml и базы strategy/kb/
content/redirects.yaml    таблица 301/308/410 как данные сборки (один хоп с любой формы старого URL)
public/                   иконки (первая — PNG 192×192 для выдачи), manifest.webmanifest, og-default.png (1200×630)
src/app/                  layouts/document.astro, middleware, styles/{tokens,index,fonts}, analytics
src/pages/                роутинг Astro ([...locale]/** + on-demand 404, healthz, robots.txt, [key].txt, api/contact)
src/widgets/              блоки каталога strategy на контракте defineBlock + каркас (header, footer, breadcrumbs)
src/features/             lead-form (форма без JS и серверный обработчик), preferences (тема и движение)
src/entities/             post (content/<locale>/*.md + covers/, Zod 4-схема, запросы), author (реестр авторов)
src/shared/               config, i18n, seo, strategy, redirects, antispam, observability, lib, ui
docker/                   4-стадийный Dockerfile, штамповка entrypoint.sh + stamp.mjs, обёртка server.mjs
e2e/ · scripts/           Playwright на prod-сборке (http/ и browser/), скрипты гейта и template-update.sh
.template/ · docs/        версия, пути и лицо шаблона (.template/{version,paths,face}); документация и формы docs/stack/
.claude/ · .agents/       правила rules/, скиллы skills/, планы plans/, guard-хук и мультиагентные симлинки
```

**Ключевые инженерные гарантии и гигиена:**
- **Static-first и один образ на все среды:** все контентные страницы пререндерятся в HTML на сборке с плейсхолдером `https://__site_origin__`; при старте контейнера `docker/entrypoint.sh` валидирует env и штампует живой `SITE_URL` без изменения `mtime`, а `docker/server.mjs` обеспечивает нормализацию URL (`301` со слеша, `//`, `/index.html`, `404` на `%2F`), защиту от сбоев адаптера и чистый дренаж по `SIGTERM`.
- **Данные из `./strategy/` и строгий FSD:** страницы собираются из блоков каталога `src/widgets/<block-id>` по планам секций, тексты и мета берутся по ключу `page/section/slot` из copy deck, контакты и реквизиты — из фактов с `machine` (строковые литералы с буквами в разметке запрещены ESLint и вычитающим тестом). Нисходящие границы FSD (`app → pages → widgets → features → entities → shared`) контролируют ESLint `boundaries` и Steiger.
- **0 JS по умолчанию и свой токен-слой:** дефолтная тема Tailwind отключена — компоненты используют только роли `src/app/styles/tokens.css` через `@theme inline` в `src/app/styles/index.css`, локальные шрифты Fonts API и медиа-примитивы (`astro:assets` AVIF + WebP, `ArtPicture`, `LoopVideo`). Клиентские скрипты разрешены только по реестру `ISLANDS` (`src/shared/config/islands.ts`) с brotli-бюджетами и строгой CSP по хешам.
- **SEO, GEO и форма без JS (152-ФЗ):** `DocumentLayout` формирует уникальные сниппеты, self-canonical, взаимный `hreflang`, OG 1200×630 и JSON-LD по типам плана в границах `head-kit` (`seo:check` сверяет разметку с видимым HTML, единую организацию и авторов по `@id`); `robots.txt` строится по реестру ботов `crawlers.yaml`, `sitemap.xml` и `rss.xml` генерируются на сборке. Форма `/api/contact` работает без JS (PRG `303`, антиспам-лестница, серверная проверка согласия ПДн, `0` PII в JSON-логах).
- **Дотошная проверка живого рантайма и ресурсная дисциплина:** гейт не ограничивается статическим анализом — негативные фикстуры `.gate-fixtures/` проверяют сами линтеры и скрипты, а `pnpm test:http` и `pnpm accept:image` поднимают реальный прод-сервер в раскладке контейнера (прод и staging, ответы под UA всех ботов реестра, чистота JSON-логов без тихих `WARN` и `ERROR`). На VPS контейнеры работают под явным `mem_limit` и `zram` (`zstd`) без ручных SSH-хотфиксов мимо Git.

**Основные скиллы обвязки (`.claude/skills/` и `.agents/skills/`):**

| Скилл | Назначение |
|---|---|
| `/smartdev` | точка входа сессии: срез состояния репо, планов, обвязки `.template/version`, стека и снимка `./strategy/` |
| `/init-service` | оркестратор первичного онбординга свежего форка от привязки к `../strategy` до готового фундамента |
| `/stack-deep-dive` | проектирование 12 платформенных артефактов `docs/stack/*.md` волнами до `status: stable` |
| `/de-template` | одноразовый разворот форка: пакет, идентичность, реальный оператор ПДн, очистка демо-контента и меты |
| `/plan` | ведение планов задач и фаз сквозных программ хаба в `.claude/plans/` (`pnpm plan:check`) |
| `/scaffold` | генерация `page`, `collection`, `block`, `feature` и `route` с тестами по снимку `./strategy/` |
| `/content` | создание и перевод записей коллекций в бюджетах выдачи и нормах GEO (`pnpm check:content`) |
| `/seo-audit` | сквозной аудит сборки, живого сервера/домена и доступности поисковым и ИИ-ботам (`pnpm geo:probe`) |
| `/release` | браузерный E2E, `pnpm audit`, сборка и приёмка образа, пуш в реестр, IndexNow и блок `INFRA HANDOFF` |
| `/upgrade` | штатный трёхсторонний перенос обновлений обвязки из канонического шаблона (`pnpm template:update`) |

## Быстрый старт и форк

### 1. Создание форка и защита шаблона от случайного push

Создайте репозиторий `<org>/site` через **Use this template** в Gitea, склонируйте его внутрь корня проекта `~/git/<org>/site`, подключите канонический шаблон без тегов и сразу закройте в него push:

```bash
cd ~/git/<org> && git clone git@git.stit.tech:<org>/site.git && cd site
git remote add --no-tags template git@git.stit.tech:stit-core/seo-frontend-template.git
git remote set-url --push template no_push
```

> **Сборка вне внутренней инфраструктуры `stit`:** шаблон не имеет приватных зависимостей и напрямую клонируется с публичного зеркала `https://github.com/stit-core/seo-frontend-template.git` (с тем же запретом `git remote set-url --push template no_push`).

### 2. Первичная привязка к проекту

Откройте сессию агента (`Claude Code, Codex, Antigravity`) и запустите `/init-service`: скилл привяжет форк к слою страницы `site/<surface>/` и пакету дизайна из `../strategy` (или локальному `./strategy/`), проведёт через `/stack-deep-dive` до зелёного `pnpm check:stack --stable`, передаст управление `/de-template` для замены лица шаблона и реквизитов оператора ПДн до чистого `pnpm check:identity`, а затем развернёт страницы и коллекции через `/scaffold` и `/content`. Полный маршрут — [`docs/getting-started.md`](docs/getting-started.md).

### 3. Локальный запуск

```bash
# Node 24 (.nvmrc) + pnpm 10 (точную версию из packageManager pnpm подтянет сам)
nvm use && npm i -g pnpm@10
pnpm install
pnpm prepare                  # установка git-хуков lefthook
pnpm dev                      # http://localhost:4321 (остановка демона Astro 7: pnpm astro dev stop)
```

Установка браузеров Playwright для браузерного E2E (`pnpm test:e2e`, шаг `/release`):

```bash
pnpm exec playwright install chromium webkit
pnpm exec playwright install-deps webkit   # Linux: системные библиотеки для WebKit
```

Локальный запуск prod-сборки со штамповкой `SITE_URL` и серверной обёрткой — точно как в контейнере:

```bash
pnpm build
DIST_DIR=dist SITE_URL=http://localhost:3000 sh docker/entrypoint.sh pnpm start
```

### 4. Штатное обновление обвязки из `template` (`/upgrade`)

```bash
pnpm template:update                        # список новых тегов шаблона в refs/template/v* и их аннотации
pnpm template:update TO=vX.Y.Z PATHS=-      # трёхсторонний перенос путей .template/paths
pnpm install && pnpm check
```

## Команды и гейты

Перед заявлением «готово» и перед push обязателен зелёный **`pnpm check`** (его же выполняет `pre-push` на чистом дереве; полный порядок шагов — [`.claude/rules/tests-pipeline.md`](.claude/rules/tests-pipeline.md#gate)).

| Команда | Назначение |
|---|---|
| `pnpm check` | единый гейт репо: планы, проза, лицо, стек, типы, линтеры, тесты, фикстуры, контент, сборка, ссылки, SEO, бюджеты и HTTP-набор |
| `pnpm dev` / `pnpm build` / `pnpm start` | dev-сервер на порту 4321 / сборка `dist/{client,server}` с плейсхолдером / запуск `docker/server.mjs` |
| `pnpm typecheck` / `pnpm lint` / `pnpm steiger` | проверка типов Astro + TS / Biome + ESLint (границы FSD и канон UI) / структура FSD |
| `pnpm format` / `pnpm format:check` | форматирование и проверка Biome + Prettier (`src/**/*.astro`) |
| `pnpm test` | Vitest (`astro` Container API + `dom`) с порогами-храповиком покрытия |
| `pnpm check:prose` / `pnpm check:identity` / `pnpm check:stack` | валидация ссылок прозы и `.template/*` / контроль лица шаблона (`.template/face`) / проверка `docs/stack/*.md` |
| `pnpm check:gate` / `pnpm check:content` / `pnpm check:links` | самопроверка на негативных `.gate-fixtures/` / схемы, даты и скрытая разметка контента / целостность ссылок сборки |
| `pnpm seo:check` / `pnpm size` | проверка `<head>`, сниппетов, JSON-LD, карты сайта, островов и серверного бандла / brotli-бюджеты `.size-limit.cjs` |
| `pnpm test:http` / `pnpm test:e2e` | HTTP-набор Playwright на prod-сборке (прод и staging, в гейте) / браузерный набор Chromium + WebKit (шаг `/release`) |
| `pnpm accept:image <image>` | приёмка собранного Docker-образа перед пушем в реестр (размер, fail-fast, штамповка, ответы, staging, `SIGTERM`) |
| `pnpm geo:probe <origin>` / `pnpm bots:sources` | GEO-проба доступности поисковым и ИИ-ботам (`/seo-audit`) / выгрузка сетей ботов для CrowdSec в `<org>/infra` |
| `pnpm indexnow <origin> [карта-до.xml] --key <ключ>` | отправка диффа новых, изменённых и удалённых URL в IndexNow после выкатки (`--send`) |
| `pnpm template:update` | статус и перенос обновлений обвязки из канонического шаблона (`--status`, `--remote`, `--annotation`, `TO=`, `PATHS=`) |

Релиз выпускается скиллом `/release` и передаёт в хаб `<org>/infra` блок `=== INFRA HANDOFF · <org>/site vX.Y.Z ===` (`WHAT`, `ACTION`, `ENV`, `AI-BOTS`, `PROXY`, `RISK`).

## Документация и статус

| Документ | Содержание |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) / [`AGENTS.md`](AGENTS.md) | операционное ядро, инварианты, стандарты дотошности и роутер для ИИ-агентов |
| [`docs/README.md`](docs/README.md) | полная карта документации и контракт чтения снимка `./strategy/` |
| [`docs/getting-started.md`](docs/getting-started.md) | пошаговый маршрут «форк → свой сайт» (`[META]`, удаляется `/de-template`) |
| [`docs/contributing.md`](docs/contributing.md) | устройство обвязки `.claude/` и `.agents/`, гейты и выпуск версий `.template/` |
| [`docs/stack/README.md`](docs/stack/README.md) | каталог 12 платформенных артефактов `docs/stack/` и порядок волн `/stack-deep-dive` |
| [`docs/reference/ecosystem.md`](docs/reference/ecosystem.md) | роль в экосистеме `stit-core`, работа из корня проекта и контракты с соседями |
| [`docs/reference/architecture.md`](docs/reference/architecture.md) | FSD под Astro внутри `src/`, блоки каталога `defineBlock` и контроль границ |
| [`docs/reference/rendering.md`](docs/reference/rendering.md) | режимы `static` / `dynamic`, карта маршрутов, нормализация URL и рецепт `cached` |
| [`docs/reference/seo.md`](docs/reference/seo.md) | устройство SEO/GEO-слоя, чек-лист новой страницы и три контура защиты staging |
| [`docs/reference/deployment.md`](docs/reference/deployment.md) | многостадийный Docker-образ, штамповка `SITE_URL`, `server.mjs` и env-контракт |
| [`docs/reference/observability.md`](docs/reference/observability.md) | структурный JSON-лог, `X-Request-Id`, `/healthz`, Sentry и замер `pnpm ttfb` |
| [`docs/reference/infra-handoff.md`](docs/reference/infra-handoff.md) | контракт сервиса `site` с хабом `<org>/infra`: среда, Traefik, CrowdSec, боты и приёмка |

**Статус шаблона (`v0.2.0`):** ядро Astro 7 (`static-first` + Node-обёртка со штамповкой `SITE_URL`), сборка страниц из блоков каталога и локального снимка `./strategy/`, токен-слой дизайн-системы, SEO/GEO-гейт `seo:check`, форма без JS с антиспам-лестницей, HTTP- и браузерный наборы Playwright, приёмка образа `accept:image`, негативный «гейт на гейт» `.gate-fixtures/` и механизм обновления форков `pnpm template:update` (`/upgrade`) стабильны и проверены полным гейтом. Завершающие фазы программы автоматизации стыка со `strategy` и экспериментов разворота ведутся по открытым планам в [`.claude/plans/`](.claude/plans/) (`audit-program.md`, `forms-consent-collections.md`, `template-lifecycle.md`), кандидаты на следующие итерации — в [`.claude/plans/backlog.md`](.claude/plans/backlog.md).

Открытый шаблон экосистемы [stit-core](https://github.com/stit-core) (вопросы и обратная связь — [Telegram @gommgo](https://t.me/gommgo)). Распространяется под лицензией **Apache-2.0** ([`LICENSE`](LICENSE)).
