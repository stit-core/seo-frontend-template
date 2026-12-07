---
description: FSD под Astro — нисходящие слои, роутинг src/pages, контракт блоков каталога widgets/<block-id> (defineBlock), Astro entries, public API, сервер и клиент; границы держит ESLint и Steiger.
paths: ["src/**/*.ts", "src/**/*.astro", "steiger.config.ts", "eslint.config.js", ".gate-fixtures/**"]
---

# FSD-архитектура (Astro)

## Слои и роутинг `src/pages`

- Строго нисходящие импорты: `app → pages → widgets → features → entities → shared`. Слои `app` и
  `shared` — sliceless; между слайсами одного слоя импорт запрещён. Единственное исключение вверх:
  `pages` импортирует `app/layouts/*` (`app` не импортирует `pages`).
- `src/pages` — файловый роутинг Astro: страница имеет один маршрут `[...locale]/<path>.astro` на
  все локали (`localeRoutes` из `shared/strategy`, дефолтная локаль без сегмента), а общую разметку
  и `.ts`-модель держит в `src/pages/_<name>/`. Служебные on-demand маршруты — `src/pages/<name>.ts`
  (`prerender = false`); `src/pages/_image.ts` закрывает `/_image` на прод-сборке (`404`).

## Блок каталога (`widgets/<block-id>`)

- Каждая секция плана страницы — слайс `widgets/<block-id>` по каталогу
  `strategy/kb/site/04-blocks/blocks.yaml` (блоков «на будущее» без секции в планах не заводят).
- Public API экспортирует контракт `<blockName>` (`defineBlock` в `model/block.ts`: варианты и виды
  слотов `text`, `action`, `untargeted`, `fact`, `media`, `unshown` только для `form-success`,
  `date`, `image`, `list`, `group`, `records`) и компонент `<BlockName>` с `BlockProps`.
- Страница передаёт пропсы секции через `<Block {...block.props(page, 'section-id', record)} />`
  (запись не перекрывает значения плана). Каркас (`header`, `footer`, `breadcrumbs`) ставит
  `DocumentLayout` из пропсов `chrome` и `crumbs`. Полноту контракта проверяет
  `src/pages/_tests/blocks.astro.test.ts`.

## Навязанные Astro entries и Public API

- `src/content.config.ts`, `src/middleware.ts`, `src/env.d.ts` — тонкие входы из списка
  `ASTRO_ENTRIES` (`eslint.config.js`, импортируют только `app` и `entities`; `content.config.ts`
  импортирует `@/entities/<x>/model/collection` напрямую без барреля и передаёт `id` авторов). Файлы
  вне слоёв запрещены (`boundaries/no-unknown-files`).
- Каждый слайс и сегмент `shared` (`@/shared/<segment>`, `@/shared/ui/<name>`, `@/shared/lib/<name>`)
  обязан иметь `index.ts` только с явными `export { x } from './…'` — без `export *`, объявлений,
  вызовов и реэкспорта `astro:*` / `node:*`. Deep-import `@/<layer>/*/*` и относительный выход из
  слайса (`../../entities/…`) запрещены; сегменты `app` импортируются по прямому пути.
- Допустимые сегменты слайса: `ui/`, `model/`, `api/`, `lib/`, `config/`, `content/` (папки
  `components/`, `utils/`, `hooks/`, `types/` запрещены Steiger `segments-by-purpose`).

## Сервер, клиент и размещение

- Frontmatter `.astro` и `.ts` исполняются на сервере. Клиентский `<script>` острова может
  импортировать только свой слайс и модули из `CLIENT_MODULES` (`@/shared/lib`, `@/shared/i18n`);
  серверные данные передаются через `data-*`. Код `src` не импортирует `scripts/`.

| зона | где живёт |
|---|---|
| оболочка, middleware (`410`, логи), токены и аналитика | `app/layouts/document.astro`, `app/middleware`, `app/styles/{tokens,index}.css`, `app/analytics` |
| конфиг (`runtime.ts`, `site.ts`, `islands.ts`), i18n, редиректы, наблюдаемость | `shared/{config,i18n,redirects,observability}`, `shared/antispam`, `shared/lib` (`+ testing`) |
| SEO (`absoluteUrl`, `SeoHead`, JSON-LD, `robots`/`sitemap`/`rss`, `crawlers.yaml`) | `shared/seo`, `src/pages/{robots.txt,[key].txt}.ts`, `src/pages/[...locale]/rss.xml.ts`, `scripts/lib/sitemap.mjs` |
| чтение снимка `./strategy/` (`virtual:strategy/<id>`, `consent/<id>`, `contract.ts`) | `shared/strategy` |
| UI-примитивы и блоки каталога | `shared/ui/{section,heading,term-list,media,action,card}`, `widgets/<block-id>` |
| коллекции, авторы и композиции блога | `entities/post`, `entities/author`, `src/pages/_blog/{*.astro,models.ts,static-paths.ts,feed.ts,images.ts}` |

## Контроль границ

Границы держит `pnpm lint` (ESLint `boundaries` + `no-restricted-imports`, `noInlineConfig` и
`--max-warnings 0` — отключение правил только с причиной в `eslint.config.js`), структуру —
`pnpm steiger`, защиту от деградации правил — `.gate-fixtures/` в `pnpm check:gate`.
