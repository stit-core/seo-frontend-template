---
description: SEO-канон шаблона — head через DocumentLayout (мета из copy deck или frontmatter, уникальные title/description в бюджетах, self-canonical, взаимный hreflang, полный OG), JSON-LD в head строго про видимое и по типам плана в границах head-kit, единая организация и авторы по @id, политика ИИ-ботов по crawlers.yaml, on-demand robots.txt и ключ IndexNow, сборочные sitemap.xml и rss.xml, три контура staging, гейты seo:check, test:http и geo:probe.
paths: ["src/shared/seo/**", "src/shared/config/site.ts", "src/app/layouts/**", "src/pages/**", "src/widgets/breadcrumbs/**", "scripts/seo-check.mjs", "scripts/lib/html.mjs", "scripts/lib/sitemap.mjs", "e2e/http/**", "public/**"]
---

# SEO-инварианты

Весь индексируемый контент отдаётся в первом HTML-ответе: `<head>` формирует
`app/layouts/document.astro` из пропсов страницы (`shared/seo/seo-head.astro`, JSON-LD из `jsonLd` и
`BreadcrumbList` из `crumbs`). Все абсолютные URL строятся через `absoluteUrl()` (`shared/seo`): на
сборке ставится плейсхолдер `https://__site_origin__` под штамповку контейнера, на on-demand —
живой `SITE_URL`.

## Страница (`<head>`)

- **Мета и сниппет**: `DocumentLayout` печатает `meta` из copy deck страницы как есть (бренд в
  `title` закладывает `strategy`, оболочка суффиксов не добавляет; у записи коллекции — frontmatter;
  у страниц `2…N` списка — с номером из словаря). `og:title`/`og:description` берутся из
  `og_title`/`og_description` copy deck с фолбэком на `title`/`description`. `title` и `description`
  обязаны быть уникальными по всей сборке; бюджеты индексируемой страницы (`scripts/lib/site-policy.mjs`
  и схемы коллекций): `title` ≤ 65 знаков, без бренда ≥ 3 слов и не общий ярлык («Контакты»,
  «О компании»), `description` — 70–170 знаков; `<meta name="keywords">` запрещён.
- **Canonical и OG**: индексируемая страница не выводит `<meta name="robots">`, несёт self-canonical
  без query и хвостового слеша (кросс-доменный canonical запрещён; регистр пути чувствителен, любые
  неканонические формы URL обёртка `docker/server.mjs` закрывает одним 301, `%2F` — 404), полный OG
  (`website`, у записи с датами — `article` и `article:*_time`), `twitter:card` и RSS autodiscovery
  своей локали. `og:image` — 1200×630 JPEG/PNG ≤ 300 КБ (`OG_IMAGE`): кадр мастера обложки
  (`ogImageOf` в `src/pages/_blog/images.ts`) или `public/og-default.png` (`OG_DEFAULT_IMAGE`).
- **Служебные страницы и staging**: маршруты `404`, `500`, подтверждение заявки и ответ формы несут
  проп `noindex` (`<meta name="robots" content="noindex">` без canonical, OG и hreflang; 404 и 410
  отдаются на языке префикса пути, `500` — на дефолтной локали). Разрешённые prerendered-маршруты с
  `noindex` перечислены в `NOINDEX_ROUTES` (`scripts/lib/site-policy.mjs`); второй законный случай —
  страница тега с числом записей локали ниже `TAG_INDEX_MIN_POSTS` (3 записи, проверяется в обе
  стороны). Не-прод закрывают три независимых контура: `ROBOTS_POLICY=noindex` (`Disallow: /` +
  `X-Robots-Tag: noindex, nofollow` от `docker/server.mjs` на каждый ответ), `basicAuth` и
  `X-Robots-Tag` на Traefik.
- **Локали и `hreflang`**: выводится только для реально существующих переводов (`translations` по
  версиям `site-map.yaml`, `findTranslation` записи, парным спискам и индексируемым тегам) — полный
  взаимный набор с self-ссылкой и `x-default` на первую доступную локаль дескриптора; при одной
  версии `hreflang` не печатается. Авторедиректов по `Accept-Language` нет; переключатель языка в
  шапке следует `untranslated_fallback` карты.
- **Публичные идентификаторы и иконки**: `SITE_VERIFICATION`, `METRIKA_ID`, `AI_BOTS_POLICY` и
  `CLEAN_PARAMS` задаются в `shared/config/site.ts` (не в env, чтобы попадать в prerender). Первая
  иконка в `<head>` — растровый `public/icon-192.png` (PNG ≥ `ICON_MIN_SIDE` = 48 px с совпадением
  реального размера файла для выдачи Google), за ней ICO и SVG.

## JSON-LD

- Печатается только в `<head>` через `<JsonLdScript>` (в `<body>` нет ни одного `<script>`,
  микроданные `itemscope`/`itemprop` запрещены). Набор типов страницы строго равен
  `seo.structured_data` её плана в границах `head-kit` для `page.page_type` (`pageAt`,
  `headKitTypes` в `shared/strategy/contract.ts`; `FAQPage`, `HowTo`, `SearchAction` не
  используются; у страниц без плана JSON-LD нет).
- **Единая организация**: узлы `Organization`/`LocalBusiness` (`ORG_TYPES`) и все ссылки на неё вне
  ролей третьих лиц (`FOREIGN_ORG_ROLES`: `worksFor`, `memberOf`, `affiliation`, `sponsor`,
  `funder`) обязаны иметь `@id` `<origin>/#org` и единое имя `SITE_NAME` (`legalName` — оператор
  плана; `WebSite` — `<origin>/#website`). Контакты, реквизиты, часы и координаты собираются из
  `machine` фактов страницы по `fields_from_facts` (`LocalBusiness` требует факт адреса и совпадение
  каналов `tel:`/`mailto:`).
- **Авторы и крошки**: автор записи из `entities/author` получает единый `@id`
  `<origin>/#author-<id>`, видимую ссылку `rel="author"` на профиль и совпадающий узел `Person` (без
  автора в записи указывается организация). `BreadcrumbList` строится с глубины ≥ 2 при
  `breadcrumbs: true` в карте (`breadcrumbsOn`) из того же пропа `crumbs`, что и видимый
  `<nav><ol>` с `aria-current="page"` на последнем пункте.
- **Разметка = видимое**: фабрики `shared/seo/json-ld.ts` покрыты Zod-схемами `JsonLdSchema`
  (`shared/lib/testing`), а `seo:check` сверяет JSON-LD с видимым HTML (исключая `hidden` и
  `aria-hidden="true"`, в нормализации `decode` + `normalizeSpace`): `headline` = `h1`, `name` узла
  `WEB_PAGE_TYPES` = `<title>`, даты (только у записей коллекций) = `<time datetime>`, `image`
  статьи = сборочные кадры 16:9, 4:3 и 1:1 (`articleImagesOf`), NAP организации = текст и ссылки
  страницы.

## `robots.txt`, `sitemap.xml`, фиды и IndexNow

- **`robots.txt`** (`prerender = false`, `Cache-Control: public, max-age=300`,
  `X-Robots-Tag: noindex`): в проде открывает `User-agent: *` / `Allow: /` (отдельные
  `noindex`-страницы в `robots.txt` не закрываются), печатает межсекционный `Clean-param` для Яндекса
  из `CLEAN_PARAMS` и абсолютный `Sitemap:`. Именные группы ИИ-ботов (`allow-all`,
  `allow-search-deny-training`, `deny-all` + мета `bingbot noarchive` / `applebot nosnippet`)
  формируются из неизменной копии `shared/seo/crawlers.yaml`, закреплённой хешем `CRAWLERS_SHA256`.
- **`sitemap.xml` и `rss.xml`**: сборочные файлы со штампуемым плейсхолдером origin. Карту генерирует
  интеграция `sitemap-from-build` (`scripts/lib/sitemap.mjs`) строго по страницам `dist/client` без
  `noindex` (`lastmod` ставится только у записей коллекций через `pageDateOf`, лимит 50 000 URL;
  `@astrojs/sitemap` не используется). Фиды `[...locale]/rss.xml` строятся через `buildFeed` (≤ 20
  записей локали без черновиков).
- **IndexNow**: on-demand маршрут `src/pages/[key].txt.ts` отдаёт `INDEXNOW_KEY` (пустой ключ или
  чужой `/*.txt`, включая `/llms.txt`, — `404 text/plain`). После выкатки `pnpm indexnow` сверяет
  живой ключ и отправляет дифф URL относительно предыдущей карты сайта (шаг `/release`).

## Гейты

- **`pnpm seo:check`** (после `build` в `pnpm check`): проверяет все перечисленные инварианты на
  собранном `dist/client` и `dist/server` (включая отсутствие `sharp` в серверном бандле, изоляцию
  `virtual:strategy/<id>` и точное совпадение импортов рантайма с `dependencies`); сам скрипт
  защищён негативной фикстурой `.gate-fixtures/seo` в `pnpm check:gate`.
- **Unit и Container API**: `shared/seo/*.test.ts` (включая RFC 9309 матрицу «политика × бот»),
  `endpoints.server.test.ts`, `pages.astro.test.ts`, `blog.astro.test.ts`.
- **HTTP-набор `pnpm test:http`** (`e2e/http/`, в `pnpm check`): проверяет прод- и staging-профили на
  запущенном сервере, штамповку origin, нормализацию URL и идентичность ответа сервера под UA всех
  ботов `crawlers.yaml`.
- **После выкатки**: `pnpm geo:probe <origin>` в `/seo-audit` (`geo_probe.py --ua-probe` соседней
  `strategy` с разбором флагов в `scripts/lib/geo-flags.mjs`) и ручная сверка в Rich Results Test,
  Schema Markup Validator и микроразметке Яндекса перед релизом.
