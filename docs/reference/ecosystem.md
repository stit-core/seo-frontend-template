# Экосистема

Краткая карта роли этого репозитория. Полный канон экосистемы и операционного флоу ведётся в хабе
`<org>/infra` (форк `project-infra-template-compose`; в корне проекта —
`../infra/docs/reference/ecosystem.md`).

## Где этот шаблон

`seo-frontend-template` — шаблон **индексируемого сайта** (`web-kind: site | landing`): контент для
поисковиков и ИИ-ответов отдаётся первым HTML-ответом без клиентского роутера. Кабинет за логином
(`web-kind: app`) строится на `spa-frontend-template`. В одном проекте могут работать оба: сайт на
корневом домене `${DOMAIN}`, кабинет на `app.${DOMAIN}`.

| задача | шаблон → форк |
|---|---|
| страницы для поиска в Google и Яндексе, услуги, кейсы, блог, лендинг | **этот шаблон** → `<org>/site` |
| личный кабинет, админка, рабочее место за логином | `spa-frontend-template` → `<org>/frontend` |

## Корень проекта и соседи

Шаблоны `stit-core/*` форкаются в репозитории организации `<org>/*`. Проект живёт в единой папке —
корне проекта `~/git/<org>/` из шаблона `harness-template` (`<org>/harness`): в корне лежат карта
`CLAUDE.md` (`AGENTS.md -> CLAUDE.md`) и общая обвязка сессии (`.claude/` и `.agents/`), а форки
репозиториев клонируются внутрь вложенными папками репо (`../<name>`). Из корня ведётся работа в
любом агенте (`Claude Code, Codex, Antigravity`, устройство корня —
[`project-root.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/project-root.md)):

```text
~/git/<org>/   ← harness-template (<org>/harness): CLAUDE.md, AGENTS.md, .claude/, .agents/, local/
├─ strategy/   ← business-strategy-template
├─ infra/      ← project-infra-template-compose
├─ site/       ← seo-frontend-template (этот репо)
├─ frontend/   ← spa-frontend-template (опционально)
├─ backend/    ← go-backend-template (опционально)
├─ <bot>/      ← telegram-bot-template (опционально)
└─ mobile/     ← mobile-template (опционально)
```

| шаблон → форк | роль |
|---|---|
| `harness-template` → `<org>/harness` | корень проекта: карта `CLAUDE.md` (`AGENTS.md`), общие запреты сессии и скиллы корня (`/init-root`, `/root-status`, `/plan-fact`) |
| `business-strategy-template` → `<org>/strategy` | design-time источник истины: бизнес, AJTBD, SWOT, Карта гипотез, Карта процесса-опыта, продукты (`vision`/`surface`; у сайта и лендинга — слой страницы `site/<surface>/` и дизайн `design/`; у кабинета — `interface`, `screens`, `fsd/<surface>/`; у бота и мобильного — `telegram-bot-flow`, `mobile`; `services` + `domains`), ИТ-периметр |
| `project-infra-template-compose` → `<org>/infra` | рантайм проекта (Docker Compose на VPS с `zram` `zstd` и `mem_limit`) и **хаб**: программы сквозных задач, выкатка через хаб (`make bump`) и приёмка (`make accept`) |
| `go-backend-template` → `<org>/backend` | Go-сервис (API и миграции), если сайту нужны внешние данные или приёмник заявок |
| `spa-frontend-template` → `<org>/frontend` | React SPA (кабинет за логином) |
| `seo-frontend-template` → `<org>/site` | **этот репо**: Astro SEO-сайт — страницы из блоков, контент, SEO/GEO, форма, Docker-образ |
| `telegram-bot-template` → `<org>/<bot>` | Telegram-бот (Python, aiogram) |
| `mobile-template` → `<org>/mobile` | KMP-приложение Android и iOS; выпуск — в магазины приложений |

Слои методов `strategy` хранятся файлами в git, а единое веб-приложение для четырёх методов (КПО,
КРИ, Карта гипотез, LinkedSWOT) развивается в организации `stit-core-app`: первый метод — Карта
процесса-опыта — выпущен и работает, остальные подключаются по его образцу. Общие библиотеки китов —
`golibinfra` (Go) и `pylibinfra` (Python); сайт их не использует. Итого 8 шаблонов и 2 библиотеки.

## Операционный флоу

1. **Корень проекта — первым.** Папка `~/git/<org>/` заводится из `harness-template` скиллом корня
   `/init-root`; внутрь вложенными папками клонируются репозитории проекта (этот — в `site/`), и из
   корня ведётся работа одной сессией агента (`Claude Code, Codex, Antigravity`).
2. **До кода — проектирование в `<org>/strategy`.** Материалы заказчика и верхние слои (по желанию) →
   продукт (`vision.md`, `surface.md`) параллельно с наброском дизайн-системы. Дальше маршруты
   расходятся по роду поверхности: у кабинета (`web-kind: app`) идут Карта реализации историй →
   экраны → макет → FSD-карта `fsd/<surface>/`; у сайта и лендинга (`web-kind: site | landing`) ни
   КРИ, ни экранов, ни `fsd/<surface>/` в `strategy` нет — скиллом `/design-deep-dive` проектируются
   слой страницы `site/<surface>/`, факты и голос (`facts*.yaml`, `voice*.yaml`) и пакет дизайна
   `design/` + `design/<surface>/` с манифестом `ready.yaml` (сам код внутри `src/` при этом
   организован по FSD под Astro).
3. **Реализация — из корня.** Сессия корня (или её фоновый субагент) заходит в `site/` с задачей или
   фазой программы хаба `<org>/infra` (`parent: infra:<slug>`) и работает **обвязкой этого репо**:
   читает `CLAUDE.md` (`AGENTS.md`), правила `.claude/rules/` (`.agents/rules/`), применяет скиллы и
   полный гейт `pnpm check`, сверяя контракты вплоть до живого HTTP-рантайма и чистоты логов. Правки
   структуры страниц, текстов или дизайн-системы вносятся в `../strategy` её скиллами и обновляются
   в локальном снимке `./strategy/`.
4. **Прямой заход в `site/`** (сессия открыта в папке репо) — штатный режим с той же обвязкой;
   требования к инфраструктуре и edge передаются блоком `=== INFRA HANDOFF ===` из `/release`
   (контракт сервиса `site` — [`infra-handoff.md`](./infra-handoff.md)).

## Что репо берёт и отдаёт

| источник | потребитель | что |
|---|---|---|
| `../strategy/docs/projects/<slug>/` (`site/<surface>/`, `facts*.yaml`, `voice*.yaml`, `design/`, `design/<surface>/ready.yaml`, `integration.md`) → снимок `./strategy/` | `site/` | бриф `site-brief.yaml`, карта `site-map.yaml`, планы секций `plans/<page>.yaml`, тексты и мета `copy/<page>*.yaml`, факты с `machine`, пакет дизайна и манифест `ready.yaml` (`ready: true`) + копии каталогов `strategy/kb/site/` — вход сборки, `/de-template` и `/scaffold` |
| `../strategy/.claude/skills/design-deep-dive/` (база знаний и утилиты) | `site/` | нормы SEO и GEO: реестр ботов `crawlers.yaml` копией в `src/shared/seo` (сверяет `pnpm geo:probe`), `geo_probe.py` в `/seo-audit`, `copy_lint.py` в `/content`; без соседней рабочей копии утилиты пропускаются |
| `docs/stack/**` (здесь) | `/de-template`, `/scaffold` | платформенные решения: паспорт сервиса, источник контента, маршруты, режимы, env |
| `docs/reference/deployment.md` (здесь) | `infra/` | env-контракт образа |
| `docs/reference/infra-handoff.md` (здесь) | `infra/` | контракт сервиса `site`: образ, требования к среде, Traefik, CrowdSec, боты и приёмка |
| образ `<registry>/<org>/site:vX.Y.Z` | `infra/` | публикует `/release` (реестр `REGISTRY_HOST`, по умолчанию `git.stit.tech`); выкатка через хаб — `make bump SVC=site TAG=vX.Y.Z` в `<org>/infra` с приёмкой `make accept SVC=site` и проверкой `make logs SVC=site` |

Резолв соседней рабочей копии задают поля `project-slug`, `strategy-path` (по умолчанию
`../strategy`) и `surface` в паспорте `docs/stack/service.md`. Чтение `strategy` одностороннее и
только на чтение.

Этот репозиторий **останавливается на образе в реестре**: деплой-команды чужих репо (`make bump`,
`make ship`, `ssh`) и ручные правки на VPS мимо Git запрещены — `/release` печатает блок
`INFRA HANDOFF`, который применяется в хабе `<org>/infra`.

## Обвязка — из шаблона

Форк создаётся через Gitea «Use this template» (история схлопывается, поэтому обычный `git merge`
апстрима не используется), сразу подключает `template` без тегов и с закрытым push
(`git remote add --no-tags template … && git remote set-url --push template no_push`), проходит
`/init-service` → `/stack-deep-dive` → `/de-template` и очищает все следы лица шаблона
(`pnpm check:identity`). Обновления правил, скиллов, скриптов и базовых слоёв форк забирает через
`pnpm template:update` (скилл `/upgrade`): трёхсторонним слиянием путей `.template/paths` от
`.template/version` до нового тега шаблона в `refs/template/*`.
