---
description: Контент в git — frontmatter и бюджеты, даты не из будущего, один h1, alt, тело без скрытой разметки, переводы и черновики, реестр авторов, тексты страниц — данные снимка ./strategy/, редиректы как данные (YAML → данные на сборке, один хоп), гейты check:content и check:links.
paths: ["strategy/**", "src/entities/*/content/**", "src/entities/*/model/schema.ts", "src/entities/*/api/**", "src/entities/author/**", "src/shared/redirects/**", "src/app/middleware/redirects.ts", "content/redirects.yaml", "astro.config.ts", "content/**", "scripts/check-content.mjs", "scripts/check-links.mjs", "scripts/lib/content.mjs"]
---

# Контент-инварианты

Контент коллекций — Markdown в git внутри слайса (`src/entities/<name>/content/`), схема — Zod в
`model/schema.ts` (прямой `import { z } from 'zod'`), коллекция — `model/collection.ts`
(`glob({ base })`), запросы — `api/queries.ts`. Тексты и планы страниц — снимок `./strategy/`.

## Файл записи и frontmatter

- **Путь и локаль**: `content/<locale>/<slug>.md`; язык задаётся каталогом (`<locale>` ∈
  `SUPPORTED_LOCALES`, поля `lang` нет), `slug` — только `a-z`, `0-9` и дефисы. Адрес — `/blog/<slug>`
  и `/<lang>/blog/<slug>`.
- **Строгая схема** (неизвестные поля запрещены): `title` (25–65 знаков) и `description` (70–170
  знаков, оба уникальны внутри локали), `pubDate`, `updatedDate?` (≥ `pubDate`; источник
  `dateModified` и `lastmod`, без правки `lastmod` = `pubDate`), `cover?` + `coverAlt?` (только
  парой), `tags` (slug'и без дублей), `draft` (дефолт `false`), `translationKey` (уникален внутри
  локали), `author?` (`id` из `src/entities/author/model/authors.ts`, передаётся в схему из
  `src/content.config.ts` и `scripts/lib/content.mjs`).
- **Даты и плейсхолдер**: YAML разбирается `js-yaml`; календарная дата считается в полночь UTC
  (`formatDate`/`isoDate` в `shared/i18n`). У опубликованной записи даты не могут быть позже дня
  проверки в поясе UTC+14 (`check:content`; будущая дата разрешена только при `draft: true`).
  Литерал `SITE_ORIGIN_PLACEHOLDER` во frontmatter и теле запрещён.

## Тело записи

- На странице ровно один `<h1>` (из `title`): в теле допустимы только `##` и глубже без скачков
  уровней (`===` и сырой `<h1>` запрещены).
- У каждой картинки — осмысленный `alt` и существующий относительный файл. Ссылки на свои страницы —
  корневые (`/blog/x`) без хвостового слеша, `.html` и ссылок на черновики; `./x.md`, `<script>`,
  `meta refresh` и абсолютные URL своего домена в теле запрещены.
- Разборщик `satteri` проверяет AST: сырой HTML с атрибутами `style`, `class`, `hidden`,
  `aria-hidden` и выравнивание колонок таблиц Markdown (`:--`, `:-:`, `--:`, генерирующее инлайн
  `style` под блокировку CSP) валят `check:content`. Редакционные нормы GEO держит скилл `/content`
  и `copy_lint.py` соседней `strategy`.

## Черновики, переводы, обложки и списки

- `draft: true` виден только в `astro dev` (`import.meta.env.DEV`); в прод-сборке его нет ни в
  списках, ни в `sitemap.xml`/`rss.xml`, ни по URL (`404`).
- Переводы связываются общим `translationKey` в параллельных каталогах локалей (`findTranslation`);
  фолбэка на другой язык нет — непереведённый адрес отдаёт `404`.
- **Обложка**: общий мастер `1600×900` в `content/covers/<translationKey>.<jpg|png>` (фото — JPEG,
  плоская графика — PNG), ключевой объект — в центральной безопасной зоне `900×900` (x `350–1250`,
  без 30 px сверху и снизу). Из него `src/pages/_blog/images.ts` режет без растяжения AVIF/WebP,
  `og:image` `1200×630` и кадры `Article` `16:9`, `4:3`, `1:1`.
- **Списки и теги**: `/blog` и `/blog/page/N` (`2…N`, без `/blog/page/1`, с суффиксом номера);
  «связанные» записи — по общему тегу локали (`linking.related_rules`). Страница тега индексируется
  от трёх опубликованных записей локали (`isTagIndexable` в `entities/post/lib/tags.ts`), ниже
  порога собирается с `noindex` вне карты сайта и `hreflang`. Маршруты строит
  `src/pages/_blog/static-paths.ts`.

## Редиректы (`content/redirects.yaml`)

- Записи `{ from, to?, status, note? }`, `status` ∈ `301 | 308 | 410` (у `410` нет `to`; `to` —
  канонический корневой путь или внешний `http(s)` URL с приведением IDN в punycode). `from` хранит
  старый адрес как был (с регистром, кириллицей, слешем и `?query`, без `%2F`/`%5C`/пробела/`#`) и
  нормализуется через `canonicalPath` (`shared/redirects`).
- Строго один хоп: без дублей `from` и цепочек `to → from`; правило на живом маршруте допустимо
  только с `?query` (срабатывает самое точное совпадение пар, сработавшие пары в `Location` не
  переносятся).
- YAML компилируется в данные на сборке (`yaml-modules`). `301`/`308` и неканонические URL отдаёт
  `docker/server.mjs` через `dist/server/redirects.mjs` до статики (`GET`/`HEAD`); `410` отдаёт
  `app/middleware` с `X-Robots-Tag: noindex` на языке префикса адреса.

## Данные страниц (`./strategy/`) и гейты

- Снимок `./strategy/` хранит слой страницы `site/<surface>/{site-brief,site-map,plans,copy}`, факты
  `facts*.yaml` (демо-факты помечены `example: true`) и неизменные копии каталогов `strategy/kb/`
  под хешем `KB_SHA256` (`kb.test.ts`). Читает их `shared/strategy`: несоответствие схеме или
  пропущенный слот `page/section/slot` роняют сборку с точным ключом.
- **`pnpm check:content`** (до `build`) и **`pnpm check:links`** (после `build`) исполняют листовые
  TS-модули без `@/`-алиасов, сверяют реестр коллекций `scripts/lib/content.mjs` и защищены
  негативными фикстурами `.gate-fixtures/{content,links}` в `pnpm check:gate`.
