# docs/ — карта документации

Документация — источник истины для всего, что разворачивается в коде. Платформенные артефакты
(`docs/stack/`) заполняет `/stack-deep-dive` до `status: stable`; слой страницы сайта
(`site/<surface>/`), факты, голос и пакет дизайна проектируются в соседней рабочей копии
`<org>/strategy` и поступают сюда локальным снимком `./strategy/`. По `stable`-артефактам и снимку
`/de-template` разворачивает фундамент, а `/scaffold` создаёт страницы, коллекции, блоки, фичи и
маршруты.

## Слои

| каталог | вопрос | вход |
|---|---|---|
| [`stack/`](./stack/README.md) | **на какой платформе работает сайт** (12 kinds, 2 условных) | `/stack-deep-dive` |
| [`reference/`](./reference/) | **как устроено то, что уже работает в шаблоне** (стационарные доки) | вручную |

## Справочники (`reference/`)

| документ | о чём |
|---|---|
| [`reference/architecture.md`](./reference/architecture.md) | FSD под Astro внутри `src/`: слои, роутинг как слой, блоки каталога, public API, кто держит границы |
| [`reference/rendering.md`](./reference/rendering.md) | режимы `static` / `dynamic`, карта маршрутов, кеш-заголовки, нормализация URL, рецепт `cached` |
| [`reference/seo.md`](./reference/seo.md) | SEO/GEO-слой, чек-лист страницы, три контура staging, чем проверяется |
| [`reference/deployment.md`](./reference/deployment.md) | Node-образ, штамповка `SITE_URL`, `server.mjs`, env-контракт |
| [`reference/observability.md`](./reference/observability.md) | JSON-лог, `X-Request-Id`, `/healthz`, Sentry по DSN, замер скорости |
| [`reference/ecosystem.md`](./reference/ecosystem.md) | место сайта среди шаблонов `stit-core`, работа из корня проекта, контракты с соседями |
| [`reference/infra-handoff.md`](./reference/infra-handoff.md) | контракт сервиса `site` с хабом `<org>/infra`: образ, среда, Traefik, CrowdSec, боты, приёмка |

## Для потребителя шаблона

- [`getting-started.md`](./getting-started.md) — путь «форк → свой сайт» (`[META]`: `/de-template` удаляет файл при развороте)
- [`contributing.md`](./contributing.md) — устройство обвязки агентов (`Claude Code, Codex, Antigravity`), правила, скиллы и версия обвязки `.template/` (наследуется форком)

## Правила и процедуры

Инварианты живут рядом с кодом в `.claude/rules/*.md` (симлинки `.agents/rules/`): в Claude Code они
подгружаются по `paths` (`forward-only` — всегда). Процедуры лежат в `.claude/skills/*` (симлинки
`.agents/skills/`). Сводная карта тем — `CLAUDE.md § Карта: где что`.

## Внешние артефакты (`<org>/strategy` → снимок `./strategy/`)

Проектирование продукта до кода ведётся в соседней рабочей копии `<org>/strategy` (форк
`business-strategy-template`; резолв — поля `project-slug`, `strategy-path` и `surface` в паспорте
`docs/stack/service.md`, по умолчанию `../strategy`). Для поверхностей рода `site` и `landing`
`strategy` **не создаёт** FSD-карту `fsd/<surface>/` — сайт строится напрямую по слою страницы и
пакету дизайна из `docs/projects/<slug>/` (проектируются скиллом `/design-deep-dive`), тогда как FSD
применяется внутри `src/` для архитектуры Astro-кода:

- **`site/<surface>/`** — слой страницы сайта: бриф `site-brief.yaml`, карта `site-map.yaml`
  (страницы, иерархия, `chrome`, `collections`), планы секций `plans/<page>.yaml`, тексты и мета по
  слотам `copy/<page>.yaml` и `copy/<page>.<lang>.yaml`;
- **`facts*.yaml` и `voice*.yaml`** — факты продукта (с полем `machine` у контактов и реквизитов) и
  профили голоса;
- **`design/` и `design/<surface>/`** — пакет дизайна (токены дизайн-системы, проза, бренд, шрифты,
  ассеты, спецификации движения) и манифест готовности `ready.yaml` (собираются единицы с
  `ready: true`);
- **каталоги базы `kb/site/`** — блоки, лид-формы, `head-kit`, реестр ботов;
- `vision.md`, `surface.md`, `integration.md` и `services/<svc>/domains/<ctx>/` — продуктовый и
  интеграционный контекст проекта.

Сборка сайта читает локальный снимок `./strategy/`, поэтому воспроизводима без соседней рабочей
копии во время `docker build`. Чтение одностороннее: этот репо в `../strategy` не пишет.

## Forward-only

Все артефакты описывают только текущее устройство: без «было / стало», встроенных журналов прошлого
и следов отменённых решений. История живёт в `git log`.
