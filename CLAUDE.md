# seo-frontend-template — гайд для агентов

Шаблон индексируемого сайта: **static-first, SSR по необходимости**. Astro 7.3 +
`@astrojs/node` (`output: 'static'`, `standalone`) / TypeScript 6 (`astro/tsconfigs/strictest`)
/ Tailwind v4 на собственном токен-слое / страница — блоки каталога strategy (`widgets/<block-id>`)
в порядке секций её плана, тексты и мета — copy deck по ключу `page/section/slot`, контакты и
реквизиты — факты: данные `strategy/` в форме снимка strategy / записи — Markdown в git внутри слайса
сущности (Content Layer `glob`, Zod 4-схема) / локали 1…N одним дескриптором (у шаблона `ru` + `en`)
/ SEO-слой `shared/seo` (мета copy deck, canonical, hreflang, OG, JSON-LD — типы плана; `robots.txt`
on-demand на runtime origin, `sitemap.xml` и `rss.xml` — файлы сборки) /
форма обратной связи без JS (PRG, антиспам-лестница, один канал доставки) / острова — предпочтения
(тема и движение) и согласие со счётчиком при заданном `METRIKA_ID` (баннер `cookie-banner`, счётчик — после
«Принять») / картинки — `astro:assets` мастерам контента,
готовые файлы ДС и ролик-петля — `shared/ui/media` / шрифты ДС — Fonts API по списку файлов / FSD под линтером
(ESLint 10 `boundaries` + `no-restricted-imports`; Steiger — структура) / Biome 2 + Prettier
(только `*.astro`) / Vitest 5 (Container API) + Playwright на prod-сборке (HTTP-набор в гейте,
браузер — в `/release`) / size-limit / pnpm 10 / lefthook. Один Node-образ на все среды:
origin штампуется при старте.

Этот файл — **ядро (always-on) + роутер**. Детали — в `docs/`, контекстные правила — в
`.claude/rules/` (подгружаются по `paths`, когда читаешь файл их темы; `forward-only` — всегда),
процедуры — в `.claude/skills/`. Карта документации — `docs/README.md`.

## Точка входа

Сюда приходят двумя путями, и в обоих работаешь обвязкой этого репо — этот файл, скиллы,
гейт `pnpm check`:

- **из корня проекта `~/git/<org>/`** — сначала проект продумывается в `<org>/strategy`, затем
  сессия корня (или её фоновый агент) приходит сюда, в `site/`, с задачей или фазой программы:
  сквозная задача — программа в `.claude/plans/` хаба `<org>/infra`, её фаза ведётся планом здесь
  (`/plan`, `parent: infra:<slug>`);
- **прямым заходом** (сессия в папке репо) — нормальный режим; то, что задевает соседей, уходит
  handoff-блоком для хаба `<org>/infra` (его печатает `/release`, контракт сервиса `site` —
  `docs/reference/infra-handoff.md`).

Не знаешь, с чего начать, — `/smartdev`: покажет состояние и назовёт следующий шаг.
Содержательное изменение идёт через план — файл в `.claude/plans/` (`/plan`: критерии приёмки,
шаги с проверками, «Где мы сейчас» для продолжения после `/clear`), бэклог —
`.claude/plans/backlog.md`; напрямую — только атомарные правки и багфиксы.

## Экосистема

Этот репо — `<org>/site`, индексируемый сайт, папка `site/` в корне проекта `~/git/<org>/`.
Соседи — sibling-checkout'ы в том же корне:

- `../strategy` (`business-strategy-template`) — design-time source of truth. FSD-карта сайта
  (`docs/projects/<slug>/fsd/<surface>/`) проектируется там (`/fsd-deep-dive`), здесь читается
  read-only (резолв — `docs/stack/service.md`): код пишется по артефактам, не наоборот, а правка
  карты — задача для strategy и её скиллов
- `../infra` (`project-infra-template-compose`) — runtime проекта на VPS и хаб: программы сквозных
  задач, выкатка. Этот репо останавливается на образе в registry (`/release`); выкатка тега — только
  там (`make bump SVC=site TAG=vX.Y.Z`)
- `../frontend` (`spa-frontend-template`) — всё за логином; `../backend` — данные извне, если нужны

Соседи, флоу и контракты — `docs/reference/ecosystem.md`; канон экосистемы —
`docs/reference/ecosystem.md` в `<org>/infra`.

## Скиллы

| скилл | когда |
|---|---|
| `/smartdev` | начало сессии, после `/clear`: где я и что дальше |
| `/plan` | любое содержательное изменение — план в `.claude/plans/` |
| `/init-service` | свежий форк: оркестратор пути «шаблон → свой сайт» |
| `/stack-deep-dive` | платформа: `docs/stack/*.md` волнами до `stable` |
| `/de-template` | разворот фундамента по stable-артефактам (на каноническом репо — никогда) |
| `/scaffold` | `page` · `collection` · `feature` · `block` · `route` по канону |
| `/content` | запись коллекции: frontmatter в бюджетах, текст для поиска и ИИ-ответов, перевод, `check:content` |
| `/seo-audit` | прогон `seo:check` + HTTP-набора + curl по домену + GEO-проба `geo:probe`, отчёт |
| `/release` | аудит прод-зависимостей, образ, приёмка, тег, пуш, handoff в `<org>/infra` |

## Команды

| команда | что делает |
|---|---|
| `pnpm dev` | `astro dev` — демон Astro 7 (`pnpm astro dev stop`), порт 4321 |
| `pnpm build` | `astro build` → `dist/{client,server}` (с плейсхолдером origin) |
| `pnpm start` | `node --env-file-if-exists=.env docker/server.mjs` — prod-сервер (требует `SITE_URL` и штамповку) |
| `pnpm typecheck` | `astro sync` + `astro-check` (чекер `@astrojs/check`; сам `astro check` при сбое загрузки чекера выходит с 0) |
| `pnpm lint` | `biome check` + `eslint --max-warnings 0` — **здесь держатся границы FSD** и канон UI |
| `pnpm format:check` | `biome format` + `prettier --check "src/**/*.astro"` |
| `pnpm test` | Vitest: проекты `astro` (node, Container API) и `dom` (happy-dom), покрытие широкого объёма с порогами |
| `pnpm test:http` | HTTP-набор `e2e/http/` после build: prod-сервер как контейнер (копия сборки, `entrypoint.sh` + `server.mjs`) на свободных портах, профили прод и staging |
| `pnpm test:e2e` | build + браузерный набор `e2e/browser/` на профилях десктопа и телефона (петля — ещё в WebKit): axe в обеих темах, раскладка шаблонов страниц, переход страниц, петля, тема, форма без JS; кадры шаблонов — `test-results/frames/` — обязательный шаг `/release` |
| `pnpm steiger` | структурный линтер FSD |
| `pnpm check:gate` | негативные фикстуры `.gate-fixtures/` обязаны валить ESLint/Steiger/Biome и свои скрипты гейта (`seo:check`, `check:links`, `check:content`, `plan:check`, `check:prose`, `check:stack`) — ровно нарушениями из `expected.json`, скрипт релиза `indexnow` — ровно его исходами на локальной заглушке, перенос обвязки `template:update` и лицо шаблона `check:identity` — исходами сценариев на мини-репо; guard-хук — отказ каждому обходу из `guard.json` |
| `pnpm check:prose` | самопроверка прозы до build: в коде прозы (`CLAUDE.md`, `README.md`, `docs/`, `.claude`) пути, `pnpm`-скрипты, скиллы и правила есть в репо (`/<имя>`, которое не скилл, — адрес сайта; в прозе путей шаблона адрес не первой локали — плейсхолдер `/<lang>`), маркеров конфликта нет ни в одном файле, строки `.template/paths` — пути репо без пробела и CR по краю, `.template/version` — `vX.Y.Z`; на каноне (`origin` — репо шаблона) тег `v*` на HEAD — эта версия и аннотирован |
| `pnpm check:identity` | лицо шаблона до build: на каноне (`origin` — репо шаблона) имя пакета — шаблона, артефактов `docs/stack/<kind>.md` нет, список `.template/face` свеж (`--write` собирает его из данных канона); в форке в его файлах — вне путей шаблона, копий каталогов базы `strategy/kb/` и планов — ни строки лица словом, и через перенос строки (имя шаблона, бренд, профили, проект брифа, оператор, его реквизиты, контакты и улица из демо-фактов), ни в одном файле — файла лица байт в байт (иконки, превью, manifest, демо-записи и обложки, `redirects.yaml`; копия шаблона на его пути — его файл), в имени пакета — ни имени шаблона; свежий форк краснеет с подсказкой `/init-service` |
| `pnpm check:stack` | стек до build: артефакт `docs/stack/<kind>.md` — по форме `_templates/<kind>.md` (её `id`, `kind`, `name`; `status` — `draft` или `stable`); у `stable` — каждая секция формы на месте и в ней решение, а не заглушка формы (курсив формы, кроме пометки `_нет_`; `<org>`, `<domain>`; ячейка и пункт из TBD, вопроса или многоточия и пустая ячейка — строкой с номером; секция из прочерков, таблица без строк); `--stable` — вход `/de-template`: все обязательные kinds и заведённые условные — `stable` |
| `pnpm check:content` | контент-гейт до build: схема каждого `.md`, даты не из будущего, тело (без скрытой разметки), переводы, ссылки, `content/redirects.yaml`, строка карты `rendering.md` у каждого on-demand маршрута |
| `pnpm check:links` | после build: все внутренние `href`/`src` в `dist/client` (и абсолютные URL своего сайта) существуют и ведут на каноническую форму адреса; ссылки без схемы на другой хост (`//contacts`) нет |
| `pnpm seo:check` | после build: у каждой страницы `dist/client` мета — copy deck её плана (у записи — frontmatter), тексты превью ссылки — copy deck или заголовок и описание; title/description уникальные, в бюджетах, не общие; self-canonical, `lang`, один h1, OG с превью ссылки 1200×630, первая иконка — PNG от 48 px, hreflang у каждой пары переводов; типы JSON-LD — ровно план страницы (снимок `strategy/`), план — в границах head-kit её типа; JSON-LD = видимое, организация одна (`@id`, имя), подпись автора ⇒ его `Person`, у человека один `@id`, даты — только у записи коллекции; карта сайта = индексируемые страницы сборки; `noindex` и чужие ресурсы — только по списку `scripts/lib/site-policy.mjs`, острова — по реестру `src/shared/config/islands.ts`: на своих страницах и в бюджете (brotli); картинки и ролики — с размерами, над h1 — с приоритетом (у петли — preload постера), шрифты — Fonts API по списку; теги индексируются от порога записей; рантайм образа (`dist/server`, `docker/*.mjs`) импортирует ровно `dependencies`; серверный бандл — без конвейера картинок (`sharp`) и с данными strategy только своих on-demand страниц |
| `pnpm size` | бюджеты `.size-limit.cjs` в brotli: CSS сборки, HTML самой тяжёлой страницы и шрифты ДС (строка — с первым файлом); серверный бандл — без сжатия |
| `pnpm ttfb <origin> <path…>` | TTFB запущенного сервера: медиана/p90 20 запросов (`scripts/ttfb.mjs`) |
| `pnpm indexnow <origin> [карта-до.xml] --key <ключ>` | после выката: адреса, которые изменил релиз, — новые, изменённые и удалённые против карты до выката; ключ сверяется с живым `/<ключ>.txt`; сухой прогон, отправка — `--send` (`scripts/indexnow.mjs`, шаг `/release`) |
| `pnpm geo:probe <origin> [strategy-path]` | GEO-шаг `/seo-audit` (вне гейта): `geo_probe.py --ua-probe` соседнего strategy по шаблонам страниц сборки, флаги B и S — «чинить», кроме ожидаемых политикой сайта; сверка копии реестра ботов с базой; без соседа — строка пропуска |
| `pnpm bots:sources` | источники сетей ботов для allowlist edge (вне гейта): первой строкой — версия реестра `crawlers.yaml`, дальше по строке на бота — назначение, токен, список сетей вендора, суффиксы rDNS; вывод — файл хаба `configs/crowdsec/ai-bots.sources` (`infra-handoff.md § Боты`) |
| `pnpm accept:image <image>` | приёмка собранного образа до пуша: размер в бюджете (255 МБ), отказ без `SITE_URL` за 20 с, штамповка (страницы, карта, фиды), статусы, canonical, robots, одна форма адреса, отказ 400 без падения на `TRACE`, staging, дренаж по SIGTERM быстрее `SHUTDOWN_TIMEOUT_MS`; TTFB — печать без порога |
| `pnpm template:update` | обвязка шаблона в форк (`scripts/template-update.sh`): версия `.template/version` и новые теги шаблона с аннотациями; `TO=vX.Y.Z` — перенос путей `.template/paths` до тега трёхсторонним слиянием (конфликты — в индексе), `FROM=` — база, `PATHS=` — и код форка; теги шаблона в форке — `refs/template/*`, не его релизы; `--status` и `--remote` — строка версии и теги remote `template` |
| `pnpm check` | **гейт**: шаги по порядку до первого красного — состав и что держит каждый: rule `tests-pipeline` § Gate |

Перед claim «готово» / push — **`pnpm check`** (его же гоняет pre-push — для пушимого HEAD на
чистом дереве).

## Карта: где что

| Тема | Где |
|---|---|
| FSD под Astro: слои, навязанные entry, блок каталога `widgets/<block-id>` и его контракт `defineBlock`, чтение `strategy/` (`shared/strategy`), public API, server-only | rule `fsd-architecture` + `docs/reference/architecture.md` |
| Данные страниц `strategy/`: снимок в форме strategy (бриф, карта, планы, copy deck, факты, копии каталогов базы), тексты по ключу `page/section/slot`, факты с `machine`, валидаторы соседа | rule `content-invariants` + скилл `/scaffold` (`page`, `block`) |
| Контент: frontmatter и бюджеты, даты не из будущего, один h1, тело без скрытой разметки, черновики, переводы, `redirects.yaml`, контент-гейты | rule `content-invariants` |
| env, `SITE_URL`, плейсхолдер и штамповка, что из env попадает в HTML | rule `env-local` |
| Режимы рендера, карта маршрутов, кеш-заголовки, канон `astro.config.ts`, рецепт D | `docs/reference/rendering.md` + rule `render-safety` |
| Тесты: два проекта Vitest, Container API, axe, Playwright, покрытие и пороги | rule `tests-pipeline` |
| UI на токенах: облик — роли и проза ДС (и для плагина `frontend-design`), страница из блоков и секций, весь текст страницы — данные (литерал — `lint` и тест), шрифты ДС (Fonts API по списку), остров предпочтений (тема и движение), картинки, ролики и LCP, scoped-CSS, 0 JS | rule `shared-ui` |
| Форма без JS: PRG, антиспам-лестница, согласие на ПДн, доставка | rule `forms-antispam` |
| Deployment: образ, entrypoint, `server.mjs`, env-контракт | `docs/reference/deployment.md` |
| SEO: head через `DocumentLayout` (мета — copy deck), hreflang, OG, JSON-LD — типы плана в границах head-kit, `robots.txt`/`sitemap.xml`/фиды/ключ IndexNow, staging в три контура, гейты `seo:check` и HTTP-набор | rule `seo-invariants` + `docs/reference/seo.md` |
| GEO (видимость в ИИ-ответах): политика ИИ-ботов из реестра базы, ботам тот же ответ, одна организация и авторы, текст записи без скрытой разметки, проба `geo:probe` | rules `seo-invariants`, `content-invariants` + скиллы `/content`, `/seo-audit` |
| Наблюдаемость: JSON-лог, `X-Request-Id`, `/healthz`, Sentry по DSN | `docs/reference/observability.md` |
| Платформа проекта: 12 kinds, порядок волн, гейт `stable` | `docs/stack/README.md` |
| Обновления стека: ритм, мажоры N / N−1, аудит, условия пересмотра | `docs/stack/dependencies.md § Обновления` (в шаблоне — `docs/stack/_templates/`) |
| Экосистема: соседи, флоу (из корня проекта или прямой заход), контракты, STOP на image-in-registry | `docs/reference/ecosystem.md` |
| Контракт сервиса `site` с `<org>/infra`: что гарантирует образ, требования к среде и edge (Traefik, CrowdSec, журнал доступа, боты), приёмка | `docs/reference/infra-handoff.md` |
| Путь потребителя шаблона: форк → свой сайт | `docs/getting-started.md` |
| Устройство `.claude`-системы (правила, скиллы, план) | `docs/contributing.md` |
| Forward-only, комментарии | rules `forward-only`, `comments` |

## Инварианты

Ядро, которое держится в любой задаче. Полная форма и причины — в rule темы (карта выше),
большую часть нарушений ловит `pnpm check`.

- Static-first: всё prerender; `prerender = false` — только служебные маршруты, со строкой в
  карте `docs/reference/rendering.md` и явным `Cache-Control`
- Один образ на все среды: `SITE_URL` — runtime; сборка печёт плейсхолдер
  `https://__site_origin__`, `docker/entrypoint.sh` штампует `dist/client` при старте
- Границы FSD держит `pnpm lint` (ESLint с резолвером) вместе с `.gate-fixtures/`; Steiger —
  структура
- 0 JS по умолчанию: исполняемый код страницы — только острова реестра `ISLANDS`
  (`src/shared/config/islands.ts`). Строка острова — основание (момент спецификации движения или
  плана страницы), страницы и бюджет в brotli; в реестре — предпочтения посетителя (тема и
  движение, инлайн-`<script>` в `<head>`) и согласие со счётчиком при заданном `METRIKA_ID`: баннер
  `cookie-banner` и счётчик после «Принять». Служебные `noindex`
  и чужие ресурсы — по спискам политики сборки `scripts/lib/site-policy.mjs`; она же строит CSP
  каждой страницы (инлайн-остров — по хешу тела)
- Тексты страниц — данные `strategy/` в форме strategy: секции — план страницы, тексты и мета — copy
  deck по ключу `page/section/slot`, контакты и реквизиты — факты; нет секции, слота, текста или факта —
  красная сборка, литерал текста в разметке страниц и блоков — красные `lint` и тест «текст страницы —
  данные». Записи — Markdown в `src/entities/<name>/content/<locale>/`; `draft: true` виден только в
  `astro dev`
- Каждая страница — через `DocumentLayout`: мета — copy deck как есть (у записи — frontmatter), типы
  JSON-LD — ровно её план в границах head-kit, секции — блоки плана по порядку (`widgets/<block-id>` на
  контракте `defineBlock`); абсолютные URL — только `absoluteUrl()` из `shared/seo`
- Форма — без JS: PRG, антиспам-лестница, тело заявки не логируется
- Лог — один `log()` из `shared/observability`, без PII
- UI — `.astro` на токен-слое `src/app/styles/index.css`; вендорные UI-киты не подключаются
- TypeScript strict; `any` в коде `src` запрещён (ESLint, кроме тестов); правило не выключается
  комментарием — только блоком `eslint.config.js` с причиной
- Комментарии — только WHY, кратко, по-русски; текст репо — forward-only

## Git workflow

- **Conventional Commits** (commitlint): `feat|fix|refactor|docs|test|chore|meta|perf|style`,
  формат `<type>(<scope>)?: <subject>`, subject ≤ 72
- **Push в `main` разрешён** (прямой или через PR); линейная история
- Хуки ставит `pnpm prepare` (`lefthook install`, хук без lefthook — отказ): pre-commit — Biome,
  Prettier (`.astro`), ESLint по staged и валидатор планов; commit-msg — commitlint; pre-push —
  `scripts/pre-push.sh`: дерево чистое, пушится HEAD, затем `pnpm check`

## Границы

Сначала спроси юзера — эти решения надолго меняют образ, зависимости или архитектуру сайта:
правка `docker/*`, `pnpm-workspace.yaml`, `package.json#dependencies`; остров без основания — момента
спецификации движения или плана страницы (с основанием он встаёт строкой `ISLANDS` с бюджетом) — или
интеграция Astro; изменение FSD-структуры (новый слой, переименование сегментов). Ослабить
гейт — выключить или смягчить правило, урезать фикстуры и `expected.json`, понизить пороги
(`scripts/`, `.gate-fixtures/`, конфиги линтеров и Vitest, `.size-limit.cjs`, `lefthook.yml`,
`.claude/`) — только по явной просьбе юзера.

Хуки не обходятся: пропуск pre-push — решение юзера, руками. Из сессии guard-хук
`.claude/hooks/guard-bash.sh` отказывает `git commit -n`, `--no-veri…`, force-push,
`core.hooksPath`, переменным lefthook (`LEFTHOOK=0`, `LEFTHOOK_EXCLUDE`…), `lefthook uninstall` и
записи в `.git/hooks` (в том числе `sed -i`) — и в теле `bash -c "…"`, `eval "…"`, `bash <<EOF`.
Это страховка от удобного обхода, а не от обфускации: конвейер в оболочку, другие интерпретаторы
и прочие пределы перечислены в шапке хука; `--no-verify` закрыт ещё и deny-правилом. `.env`,
`*.pem`, `*.key` не коммитятся (`.gitignore`), а инструменты Read и Edit к ним закрыты (deny; Bash
это не закрывает): секреты живут только в env контейнера.

## Долгосрочное знание

Авто-память не используется: знание, которое должно пережить сессию, записывается в репо —
`CLAUDE.md`, `.claude/rules/`, `state/` скиллов, `docs/`.
