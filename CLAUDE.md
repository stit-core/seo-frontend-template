# seo-frontend-template — гайд для агентов

Шаблон индексируемого сайта стандарта `stit-core`: **static-first, SSR по необходимости**. Astro 7.3 +
`@astrojs/node` (`output: 'static'`, `standalone`), TypeScript 6 (`astro/tsconfigs/strictest`),
Tailwind v4 на собственном токен-слое дизайн-системы и FSD под линтером внутри `src/` (ESLint 10
`boundaries` + `no-restricted-imports`, Steiger). Один Node-образ работает на всех средах:
`SITE_URL` штампуется в статику при старте контейнера.

Страницы собираются из блоков каталога (`widgets/<block-id>`) по секциям плана из локального снимка
`./strategy/`: тексты и мета берутся из copy deck по ключу `page/section/slot`, контакты и
реквизиты — из фактов (`facts*.yaml`), записи коллекций — из Markdown в git (Content Layer `glob`,
Zod 4), локали `1…N` задаются одним дескриптором (в шаблоне `ru` + `en`). SEO-слой `shared/seo`
формирует мету, canonical, hreflang, OG, JSON-LD по типам плана, on-demand `robots.txt` и сборочные
`sitemap.xml` / `rss.xml`. Форма обратной связи работает без JS (PRG 303, антиспам-лестница, один
канал доставки); клиентский JS ограничен реестром островов `ISLANDS` (предпочтения темы и движения,
согласие со счётчиком после «Принять»). Мастера картинок идут через `astro:assets`, готовые файлы и
ролики-петли ДС — через `shared/ui/media`, шрифты — через Fonts API. Код держат Biome 2, Prettier
(`*.astro`), Vitest 5 (Container API), Playwright на prod-сборке (HTTP-набор в гейте, браузерный — в
`/release`), `size-limit`, pnpm 10 и lefthook.

Этот файл (`CLAUDE.md`, симлинк `AGENTS.md -> CLAUDE.md`) — **ядро (always-on) + роутер** для
ИИ-агентов (`Claude Code, Codex, Antigravity`). Детали — в `docs/`, контекстные правила — в
`.claude/rules/` (симлинки `.agents/rules/`, в Claude Code подгружаются по `paths`, `forward-only` —
всегда), процедуры — в `.claude/skills/` (симлинки `.agents/skills/`). Карта документации —
`docs/README.md`.

## Точка входа

Сюда приходят двумя путями, и в обоих работа ведётся обвязкой этого репо — этот файл, скиллы и гейт
`pnpm check`:

- **из корня проекта `~/git/<org>/`** (`<org>/harness` из `harness-template`) — сначала проект
  продумывается в `<org>/strategy`, затем сессия корня (или её фоновый субагент) приходит во
  вложенную папку `site/` с задачей или фазой программы: сквозная задача ведётся программой в
  `.claude/plans/` хаба `<org>/infra`, её фаза — планом здесь (`/plan`, `parent: infra:<slug>`);
- **прямым заходом** (сессия в папке репо) — штатный режим; требования к окружению и соседям уходят
  блоком `INFRA HANDOFF` для хаба `<org>/infra` (его печатает `/release`, контракт сервиса `site` —
  `docs/reference/infra-handoff.md`).

Не знаешь, с чего начать, — запусти `/smartdev`: покажет состояние и назовёт следующий шаг.
Содержательное изменение идёт через план в `.claude/plans/` (`/plan`: критерии приёмки, шаги с
проверками, «Где мы сейчас» для продолжения после `/clear`), бэклог — `.claude/plans/backlog.md`;
напрямую делаются только атомарные правки и багфиксы (начиная с воспроизводящего теста).

## Экосистема

Этот репо — `<org>/site`, индексируемый сайт (`web-kind: site | landing`), вложенная папка `site/`
в корне проекта `~/git/<org>/` рядом с соседними рабочими копиями:

- `../strategy` (`business-strategy-template`) — design-time источник истины. Для сайтов и лендингов
  `strategy` **не создаёт** FSD-карту `fsd/<surface>/` (FSD используется только для организации
  кода внутри `src/`): там скиллом `/design-deep-dive` проектируются слой страницы
  `docs/projects/<slug>/site/<surface>/` (`site-brief.yaml`, `site-map.yaml`, `plans/<page>.yaml`,
  `copy/<page>*.yaml`), факты и голос (`facts*.yaml`, `voice*.yaml`) и пакет дизайна (`design/` и
  `design/<surface>/ready.yaml`). Сайт читает их только на чтение из локального снимка `./strategy/`
  (резолв соседа — `docs/stack/service.md`); правки структуры страниц, текстов и дизайна вносятся в
  `strategy` её скиллами.
- `../infra` (`project-infra-template-compose`) — рантайм проекта на VPS и хаб: программы сквозных
  задач, выкатка через хаб и приёмка. Этот репо останавливается на образе в реестре (`/release`);
  выкатка тега — только там (`make bump SVC=site TAG=vX.Y.Z`).
- `../frontend` (`spa-frontend-template`) — кабинет за логином (`web-kind: app`); `../backend`
  (`go-backend-template`) — HTTP API и приёмник заявок, если они есть в проекте.

Соседи, флоу и контракты — `docs/reference/ecosystem.md`; полный канон экосистемы —
`../infra/docs/reference/ecosystem.md`.

## Скиллы

| скилл | когда |
|---|---|
| `/smartdev` | начало сессии, после `/clear`: где я и что дальше |
| `/plan` | любое содержательное изменение — план в `.claude/plans/` |
| `/init-service` | свежий форк: оркестратор пути «шаблон → свой сайт» |
| `/stack-deep-dive` | платформа: `docs/stack/*.md` волнами до `stable` |
| `/de-template` | разворот фундамента по `stable`-артефактам и снимку `./strategy/` (на каноне — никогда) |
| `/scaffold` | `page` · `collection` · `feature` · `block` · `route` по канону |
| `/content` | запись коллекции: frontmatter в бюджетах, текст для поиска и ИИ-ответов, перевод, `check:content` |
| `/seo-audit` | прогон `seo:check` + HTTP-набора + curl по домену + GEO-проба `geo:probe`, отчёт |
| `/release` | браузерный E2E, аудит зависимостей, образ, приёмка, тег, пуш, handoff в `<org>/infra` |
| `/upgrade` | перенос новой версии обвязки шаблона (`pnpm template:update`) до тега `vX.Y.Z` |

## Команды

| команда | что делает |
|---|---|
| `pnpm dev` | `astro dev` — демон Astro 7 (`pnpm astro dev stop`), порт 4321 |
| `pnpm build` | `astro build` → `dist/{client,server}` (с плейсхолдером origin) |
| `pnpm start` | `node --env-file-if-exists=.env docker/server.mjs` — prod-сервер (требует `SITE_URL` и штамповку) |
| `pnpm typecheck` | `astro sync` + `astro-check` (чекер `@astrojs/check`; сам `astro check` при сбое загрузки чекера выходит с 0) |
| `pnpm lint` | `biome check` + `eslint --max-warnings 0` — **здесь держатся границы FSD** и канон UI |
| `pnpm format:check` | `biome format` + `prettier --check "src/**/*.astro"` |
| `pnpm test` | Vitest: проекты `astro` (node, Container API) и `dom` (happy-dom), покрытие с порогами-храповиком |
| `pnpm test:http` | HTTP-набор `e2e/http/` после build: prod-сервер как контейнер (копия сборки, `entrypoint.sh` + `server.mjs`) на свободных портах, профили прод и staging |
| `pnpm test:e2e` | build + браузерный набор `e2e/browser/` на профилях десктопа и телефона (петля — ещё в WebKit): axe в обеих темах, раскладка шаблонов страниц, переход страниц, петля, тема, согласие со счётчиком, форма без JS; кадры — `test-results/frames/` — обязательный шаг `/release` |
| `pnpm steiger` | структурный линтер FSD |
| `pnpm check:gate` | негативные фикстуры `.gate-fixtures/` обязаны валить ESLint/Steiger/Biome и скрипты гейта (`seo:check`, `check:links`, `check:content`, `plan:check`, `check:prose`, `check:stack`) ровно нарушениями из `expected.json`, `indexnow` — на локальной заглушке, `template:update` и `check:identity` — на мини-репо, guard-хук — на обходах из `guard.json` |
| `pnpm check:prose` | самопроверка прозы до build: в коде прозы (`CLAUDE.md`, `README.md`, `docs/`, `.claude`) пути, `pnpm`-скрипты, скиллы и правила есть в репо (в путях шаблона адрес не первой локали — `/<lang>`), маркеров конфликта нет, строки `.template/paths` — пути репо без пробела и CR по краю, `.template/version` — `vX.Y.Z`; на каноне тег `v*` на HEAD равен версии и аннотирован |
| `pnpm check:identity` | лицо шаблона до build: на каноне имя пакета — шаблона, артефактов `docs/stack/<kind>.md` нет, `.template/face` свеж (`--write`); в собственных файлах форка нет ни строки, ни файла лица шаблона, в имени пакета нет имени шаблона; свежий форк краснеет с подсказкой `/init-service` |
| `pnpm check:stack` | стек до build: `docs/stack/<kind>.md` по форме `_templates/<kind>.md`; у `stable` все секции формы на месте и содержат решение без заглушек; `--stable` — вход `/de-template` |
| `pnpm check:content` | контент-гейт до build: схема каждого `.md`, даты не из будущего, тело без скрытой разметки, переводы, ссылки, `content/redirects.yaml`, строка карты `rendering.md` у каждого on-demand маршрута |
| `pnpm check:links` | после build: все внутренние `href`/`src` в `dist/client` существуют и ведут на каноническую форму адреса; ссылок вида `//contacts` нет |
| `pnpm seo:check` | после build: мета из copy deck или frontmatter, уникальные `title`/`description` в бюджетах, self-canonical, `lang`, один `h1`, OG 1200×630, первая иконка PNG ≥ 48 px, взаимный `hreflang`, JSON-LD по плану в границах `head-kit` и строго по видимому (единая организация и авторы по `@id`), `sitemap.xml` = индексируемые страницы, `noindex` и внешние ресурсы по политике `scripts/lib/site-policy.mjs`, острова по реестру `src/shared/config/islands.ts` в бюджете, медиа с размерами и LCP-приоритетом, шрифты через Fonts API, рантайм импортирует ровно `dependencies`, серверный бандл без `sharp` и только со своими `virtual:strategy/<id>` |
| `pnpm size` | бюджеты `.size-limit.cjs` в brotli: CSS сборки, HTML самой тяжёлой страницы и шрифты ДС; серверный бандл — без сжатия |
| `pnpm ttfb <origin> <path…>` | TTFB запущенного сервера: медиана/p90 20 запросов (`scripts/ttfb.mjs`) |
| `pnpm indexnow <origin> [карта-до.xml] --key <ключ>` | после выкатки: дифф новых, изменённых и удалённых URL против карты до выкатки со сверкой живого `/<ключ>.txt`; сухой прогон, отправка — `--send` (`scripts/indexnow.mjs`, шаг `/release`) |
| `pnpm geo:probe <origin> [strategy-path]` | GEO-шаг `/seo-audit` (вне гейта): `geo_probe.py --ua-probe` соседней `strategy` по шаблонам страниц сборки, сверка `crawlers.yaml` с базой; без соседа — строка пропуска |
| `pnpm bots:sources` | источники сетей ботов реестра `crawlers.yaml` для файла хаба `configs/crowdsec/ai-bots.sources` (`docs/reference/infra-handoff.md § Боты`) |
| `pnpm accept:image <image>` | приёмка образа до пуша: размер ≤ 255 МБ, отказ без `SITE_URL` за 20 с, штамповка, статусы, canonical, robots, одна форма адреса, отказ 400 без падения на `TRACE`, staging, дренаж по `SIGTERM` быстрее `SHUTDOWN_TIMEOUT_MS` |
| `pnpm template:update` | обвязка шаблона в форк (`scripts/template-update.sh`, скилл `/upgrade`): новые теги шаблона и аннотации; `TO=vX.Y.Z` — трёхстороннее слияние `.template/paths` (и кода форка по `PATHS=`); `--status`, `--remote`, `--annotation <тег>` |
| `pnpm check` | **полный гейт**: шаги по порядку до первой ошибки — состав в rule `tests-pipeline` § Gate |

Перед заявлением «готово» и перед push обязателен зелёный **`pnpm check`** (его же запускает
`pre-push` на чистом дереве для пушимого `HEAD`).

## Карта: где что

| Тема | Где |
|---|---|
| FSD под Astro: слои, навязанные entry, блок каталога `widgets/<block-id>` и его контракт `defineBlock`, чтение `./strategy/` (`shared/strategy`), public API, сервер и клиент | rule `fsd-architecture` + `docs/reference/architecture.md` |
| Данные страниц `./strategy/`: снимок слоя `site/<surface>/` (бриф, карта, планы, copy deck), факты с `machine`, копии каталогов базы `kb/`, валидаторы соседа | rule `content-invariants` + скилл `/scaffold` (`page`, `block`) |
| Контент: frontmatter и бюджеты, даты не из будущего, один `h1`, тело без скрытой разметки, черновики, переводы, `content/redirects.yaml`, контент-гейты | rule `content-invariants` |
| env, `SITE_URL`, плейсхолдер и штамповка, публичные идентификаторы сборки и секреты | rule `env-local` |
| Режимы рендера, карта маршрутов, кеш-заголовки, канон `astro.config.ts`, единая CSP, рецепт `cached` | `docs/reference/rendering.md` + rule `render-safety` |
| Тесты: два проекта Vitest, Container API, axe, Playwright, верификация рантайма, храповик покрытия | rule `tests-pipeline` |
| UI на токенах: роли и проза ДС, страница из секций и блоков, весь текст страницы — данные, шрифты Fonts API, тема и движение, медиа и LCP, scoped-CSS, 0 JS по умолчанию | rule `shared-ui` |
| Форма без JS: PRG 303, антиспам-лестница, согласие на ПДн, доставка без PII в логах | rule `forms-antispam` |
| Деплоймент: образ, `entrypoint.sh`, `server.mjs`, env-контракт | `docs/reference/deployment.md` |
| SEO и GEO: `<head>` через `DocumentLayout`, `hreflang`, OG, JSON-LD по плану и `head-kit`, `robots.txt` и политика ИИ-ботов, `sitemap.xml`, фиды, IndexNow, три контура staging | rule `seo-invariants` + `docs/reference/seo.md` + скиллы `/content`, `/seo-audit` |
| Наблюдаемость: JSON-лог, `X-Request-Id`, `/healthz`, Sentry по DSN | `docs/reference/observability.md` |
| Платформа проекта: 12 kinds, порядок волн, гейт `stable` и политика обновлений | `docs/stack/README.md`, `docs/stack/_templates/dependencies.md` |
| Экосистема и контракт сервиса `site` с `<org>/infra` (среда, Traefik, CrowdSec, боты, приёмка) | `docs/reference/ecosystem.md`, `docs/reference/infra-handoff.md` |
| Путь потребителя шаблона: форк → свой сайт | `docs/getting-started.md` |
| Устройство обвязки агентов и версия шаблона `.template/` | `docs/contributing.md` |
| Forward-only, архитектурная гигиена и комментарии | rules `forward-only`, `comments` |

## Инварианты

Ядро для любой задачи (детали — в rule темы, большинство нарушений ловит `pnpm check`):

- Static-first: всё prerender по умолчанию; `prerender = false` — только служебные маршруты со
  строкой в карте `docs/reference/rendering.md` и явным `Cache-Control`.
- Один образ на все среды: `SITE_URL` — runtime; сборка печёт плейсхолдер
  `https://__site_origin__`, `docker/entrypoint.sh` штампует `dist/client` при старте.
- Границы FSD в `src/` держит `pnpm lint` (ESLint с резолвером) вместе с `.gate-fixtures/`;
  Steiger — структуру.
- 0 JS по умолчанию: исполняемый код страницы — только острова реестра `ISLANDS`
  (`src/shared/config/islands.ts`) с основанием, списком страниц и brotli-бюджетом (предпочтения
  темы и движения в `<head>` и согласие со счётчиком `cookie-banner` при заданном `METRIKA_ID` —
  загрузка `tag.js` строго после «Принять»). Служебные `noindex`, внешние ресурсы и CSP каждой
  страницы строит `scripts/lib/site-policy.mjs`.
- Тексты страниц — данные `./strategy/`: секции — план страницы, тексты и мета — copy deck по ключу
  `page/section/slot`, контакты и реквизиты — факты; отсутствие секции, слота, текста или факта
  роняет сборку, строковый литерал с буквами в разметке `src/pages` и `src/widgets` роняет `lint` и
  тест страниц. Записи коллекций — Markdown в `src/entities/<name>/content/<locale>/`; `draft: true`
  виден только в `astro dev`.
- Каждая страница рендерится через `DocumentLayout`: мета из copy deck (у записи — frontmatter),
  типы JSON-LD строго по плану в границах `head-kit`, секции — блоки `widgets/<block-id>` на
  контракте `defineBlock`; абсолютные URL — только через `absoluteUrl()` из `shared/seo`.
- Форма — без JS: PRG 303, антиспам-лестница, тело заявки никогда не пишется в лог.
- Лог — единый `log()` из `shared/observability`, без PII.
- UI — `.astro` на токен-слое `src/app/styles/index.css`; вендорные UI-киты не подключаются.
- TypeScript strict; `any` в коде `src` запрещён (кроме тестов); правила ESLint не отключаются
  инлайн-комментарием — исключения оформляются только блоком в `eslint.config.js` с причиной.
- Комментарии — только WHY, кратко, по-русски; все тексты репо — `forward-only`.

## Дотошность и гигиена

- **Глубокое многошаговое мышление до действий (`thinking`).** Краткость относится только к ответам
  человеку, но никогда — к внутреннему размышлению агента: перед планом, архитектурным выбором,
  правкой кода, командами и делегированием субагентам прокручивай систему целиком, альтернативы,
  контрпримеры, гонки, скрытые зависимости и краевые режимы до полной непротиворечивости.
- **Проверка живого рантайма вместо догадок.** Не останавливайся на первой правдоподобной гипотезе
  или формально «зелёной» статической сборке: проверяй реальный HTTP/SSR-процесс (`docker/server.mjs`
  после штамповки `SITE_URL`), граничные режимы (холодный старт и отказ без `SITE_URL`, рестарт без
  порчи `mtime`, неканонические URL и `%2F`, пустые и враждебные поля формы, `ROBOTS_POLICY=noindex`,
  разные файловые системы и локали) и бюджеты `size-limit` / `ISLANDS`.
- **Сверка сквозь все слои до первопричины.** Перепроверяй допущения через весь контур (`strategy` ↔
  снимок `./strategy/` ↔ сборка `dist/{client,server}` ↔ заголовки/CSP/JSON-LD ↔ Docker-образ и
  Compose с явным `mem_limit` и `zram` `zstd` на VPS ↔ живой процесс и логи), раскручивая любое
  расхождение до корневой причины и подтверждая эффект полным гейтом `pnpm check`.
- **Чистая архитектура и запрет правок мимо Git.** При замене решения удаляй мёртвый код, снятые
  блоки/стили, устаревшие ключи `.env.example` и закрытые планы тем же коммитом. Изменения структуры
  страниц, текстов и ДС сначала фиксируются в `strategy/`, окружения и edge — в коде и хабе `infra/`;
  ручные хотфиксы по SSH на сервере мимо Git запрещены.
- **Чистота логов и уборка за собой.** Перед закрытием задачи и после выкатки проверяй JSON-логи
  процесса на отсутствие тихих `WARN`, `ERROR`, лишних ретраев и зависших демонов (`astro dev`);
  все временные сборки, файлы, одноразовые контейнеры и отработанные `git worktree` гарантированно
  убирай за собой.

## Git workflow

- **Conventional Commits** (commitlint): `feat|fix|refactor|docs|test|chore|meta|perf|style`,
  формат `<type>(<scope>)?: <subject>`, `subject ≤ 72`, строки тела `≤ 100`, по-русски.
- **Push в `main` разрешён** (прямой или через PR); линейная история.
- Хуки ставит `pnpm prepare` (`lefthook install`, хук без lefthook — отказ): `pre-commit` — Biome,
  Prettier (`.astro`), ESLint по staged и валидатор планов; `commit-msg` — commitlint; `pre-push` —
  `scripts/pre-push.sh`: чистое дерево, пушится `HEAD`, затем `pnpm check`.

## Границы

Сначала спроси пользователя — эти решения надолго меняют образ, зависимости или архитектуру сайта:
правка `docker/*`, `pnpm-workspace.yaml`, `package.json#dependencies`; остров без основания (момента
спецификации движения или плана страницы) или интеграция Astro; изменение FSD-структуры (новый слой,
переименование сегментов). Ослабить гейт — выключить или смягчить правило, урезать фикстуры и
`expected.json`, понизить пороги (`scripts/`, `.gate-fixtures/`, `.template/`, конфиги линтеров и
Vitest, `.size-limit.cjs`, `lefthook.yml`, `.claude/`) — только по явной просьбе пользователя.

Хуки не обходятся: пропуск `pre-push` — решение человека, руками. Из сессии `.claude/hooks/guard-bash.sh`
блокирует `git commit -n`, `--no-veri…`, force-push, `core.hooksPath`, переменные `LEFTHOOK*`,
`lefthook uninstall` и запись в `.git/hooks` (включая `sed -i`, `bash -c`, `eval`, heredoc), а
`.claude/settings.json` дополняет это матрицей `permissions.deny`. Файлы `.env*` (кроме
`.env.example`), `.agent-session*`, `*.pem`, `*.key` не коммитятся и закрыты для `Read`/`Edit`:
секреты живут только в окружении контейнера.

## Долгосрочное знание

Автопамять отключена: всё знание, которое должно пережить сессию, фиксируется в репозитории —
`CLAUDE.md`, `.claude/rules/`, `state/` скиллов, `docs/`.
