---
description: UI — .astro-компоненты на ролях дизайн-системы (tokens.css и слой @theme inline), страница из секций и блоков каталога widgets/<block-id> (весь текст — данные), шрифты через Fonts API, тема и движение (data-theme, data-motion, инлайн-остров предпочтений, CSS View Transitions), scoped-CSS только для layout, картинки и петли через astro:assets и shared/ui/media, 0 JS по умолчанию (острова строго по реестру ISLANDS).
paths: ["src/**/ui/**", "src/pages/**/*.astro", "src/app/styles/**", "src/app/layouts/**", "src/app/analytics/**", "src/shared/ui/**", "src/features/preferences/**"]
---

# UI-компоненты

Компоненты пишутся как `.astro` на собственном токен-слое. Вендорные UI-киты и сторонние стили не
подключаются: импорт любого `.css`, кроме `@/app/styles/index.css`, валит ESLint. Облик строится
строго на ролях токен-слоя и прозе ДС (`design/DESIGN.md` в `strategy`; плагин `frontend-design`
ограничен ими и не выбирает свои цвета, шрифты или анимации).

## Токены и слой сопоставления

- **Файл токенов** `src/app/styles/tokens.css` (форма производного `ds_build` из
  `design/system.tokens.css`): имена переменных повторяют путь токена (`--color-bg-canvas`), темы и
  сокращённое движение задаются блоками `[data-theme]`, `prefers-color-scheme` и `[data-motion]`.
  Файл обновляется заменой целиком и не форматируется (`biome.json`).
- **Слой сопоставления** `@theme inline` в `src/app/styles/index.css` — единственное место, знающее
  переменные ДС (`var(--…)` вне него запрещён). Дефолтная тема Tailwind отключена (`--*: initial`):
  `text-zinc-500`, `font-semibold`, `mt-4`, `sm:block` не генерируют CSS. Ключи привязаны к
  пространству своего свойства (`--background-color-*`, `--text-color-*`, `--border-color-*`,
  `--outline-color-*`, `--text-decoration-color-*`).
- **Роли цвета**: `bg-canvas`, `bg-surface`, `bg-subtle`, `bg-accent`, `bg-accent-solid`,
  `bg-accent-solid-hover`, `bg-danger`; `text-primary`, `text-secondary`, `text-on-accent`,
  `text-accent`, `text-danger`; `border-subtle`, `border-strong` (контраст поля ≥ 3:1),
  `border-accent`, `border-danger`, `border-focus-ring`; `decoration-accent`, `outline-focus-ring`.
- **Роли текста** (`text-<роль>` задаёт гарнитуру через `--typeface-<роль>`, кегль, интерлиньяж,
  насыщенность и трекинг разом): `text-page-title`, `text-page-title-lg` (`hero-text` от `tablet`),
  `text-section`, `text-card-title`, `text-lead`, `text-body`, `text-body-long`, `text-body-strong`,
  `text-label`, `text-helper`, `text-button`, `text-code`. Строчное выделение (`b`, `strong`) берёт
  вес `font-strong`, сохраняя размер родителя.
- **Отступы, размеры и сетка**: шкала `space.*` (`mt-md`, `gap-x-lg`, `size-md`; из чисел допустим
  только `0`), ритм `px-page-x`, `section-s|m|l`, `mt-stack-display`; размеры `min-h-control-md`,
  `size-icon-md`, `w-thumbnail`, `grid-cols-terms`; контейнеры `max-w-measure` (~60–75 знаков),
  `max-w-container`, `max-w-container-wide` (доступны только в `shared/ui/section`); радиусы
  `rounded-focus|code|control|panel`; линии `border`, `border-b`, `border-l-thick`,
  `decoration-thin|thick`, `underline-offset-link|marker`, `outline-focus`, `outline-offset-focus`;
  брейкпоинты `tablet:` (40rem) и `desktop:` (60rem).
- **Движение**: роли `duration-hover` (`ease-out`) и `duration-page` (`ease-in-out`). Базовый слой
  задаёт `transition-property: none`. Отклик без смещения (`transition-colors`,
  `transition-opacity`) работает всегда; любое движение со смещением (`animate-*`,
  `transition-transform`, `transition-all`, `transition`, `scroll-smooth`) пишется строго под
  вариантом `motion:`.
- **Классы-компоненты** в `index.css`: `.button` (акцентная заливка и прозрачная рамка для
  `forced-colors`), `.field`, `.note`, `.section-title`, `.prose`, `.touch-target` (≥ 44 px при
  `pointer: coarse`, WCAG 2.5.8 — обязателен для интерактивных ссылок вне текста), `.honeypot`
  (скрытие ловушки формы в общем CSS без второго файла стилей).
- **Переносы**: `body` несёт `overflow-wrap: anywhere` без `hyphens: auto`; реквизиты и контакты
  (`footer-legal`, `contact-info`) форматируются через `bindNumbers` (`shared/lib`) с неразрывными
  пробелами.
- **Запреты ESLint в `.astro`**: инлайн-`style`; произвольные значения `w-[…]` / `bg-(--…)` и
  селекторы `[&>a]:` (разрешены только `aria-[…]:` и `data-[…]:`); числовые утилиты (кроме счёта и
  позиций сетки: `grid-cols-*`, `col-span-*`, `col-start-*`, `order-*`, `z-*`, `flex-1`, `grow-*`,
  `columns-*`, `line-clamp-*`, `nth-*:`, `0`); утилиты с зашитым значением (`leading-none`,
  `rounded-full`, `outline`, `ring`, `inset-ring`, `grayscale`, `invert`, `sepia`, `ease-linear`);
  движение без `motion:` или под `motion-safe:`/`motion-reduce:`; SMIL-теги в SVG; `var(--…)`; сырые
  цвета (в `fill`/`stroke` SVG допустимы только `currentColor`, `none`, `url(#…)`); классы из
  переменных или словарей (`class` / `class:list` принимают только строковые литералы и условные
  выражения с литералами, внешний класс передаётся через `const { class: className } = Astro.props`).
- **Тест токен-слоя** `app/styles/index.server.test.ts` проверяет компиляцию всех классов `.astro`,
  полноту переменных `tokens.css`, `color-scheme` и контраст всех пар `PAIRS` в каждой теме (текст
  ≥ 4,5:1; границы полей, акцент и кольцо фокуса ≥ 3:1; новая пара ролей добавляется в `PAIRS`).

## Шрифты (`src/app/styles/fonts.ts` и Fonts API)

- Список `src/app/styles/fonts.ts` описывает WOFF2-файлы в `src/app/styles/fonts/` (семейство, вес,
  начертание, `unicodeRange`, `preload`), по которым локальный провайдер Fonts API в
  `astro.config.ts` и `<Font>` в оболочке генерируют `@font-face` и переменную `--font-<ключ>`. В
  `tokens.css` гарнитура роли ссылается на `var(--font-<ключ>, <стек>)`. Пустой список = системные
  стеки и 0 байт шрифтов.
- Консистентность ролей, переменных и файлов держит `app/styles/fonts.test.ts`; `seo:check`
  проверяет, что `@font-face` создан только Fonts API и preload не превышает `FONT_PRELOAD_MAX`
  (2 файла); вес шрифтов фиксируется в `.size-limit.cjs` с запасом ≥ 10 %. При смене гарнитуры форк
  перемеряет `size.measure` в ДС (строка тела ≤ 75 знаков).

## Страница — из секций и блоков

- `<main>` в оболочке не имеет ширины, фона и отступов. Каждый его ребёнок — `Section`
  (`shared/ui/section`), обязанная иметь подпись (`labelledby` или `label`), контейнер `width`
  (`reading` | `page` | `wide` | `full`), фон `tone` и шаг `rhythm` (`s` | `m` | `l`). Каркас вне
  `<main>` использует `Container` из того же модуля; `max-w-*` и `container` вне
  `shared/ui/section` запрещены ESLint.
- Примитивы: `Heading` (`shared/ui/heading`, `level` или `kind="display"`, вне блоков `h1` несёт
  `id="page-title"`), `TermList`/`Term` (`shared/ui/term-list`), `ActionLink` (`shared/ui/action`:
  главный CTA — `.button`, вторичный — ссылка с `touch-target` и `hreflang` при иноязычной цели),
  `Card` (`shared/ui/card`).
- **Блоки каталога** `widgets/<block-id>` (rule `fsd-architecture`) рендерят `Section` с `id` секции
  плана и заголовком уровня анатомии. Каркас (`header`, `footer`, `breadcrumbs`) ставит оболочка по
  секциям плана с учётом снимаемых вариантом элементов (`drops`).
- **Весь текст страницы — данные**: блоки и страницы получают текст из copy deck, фактов, записей
  коллекций и словаря UI-подписей (`shared/i18n`). Строковые литералы с буквами в разметке и
  текстовых атрибутах (`TEXT_ATTRIBUTES`, кроме пропсов `NOT_TEXT`) `src/pages` и `src/widgets`
  валят ESLint и вычитающий тест страниц (`pages.astro.test.ts`, `contact.astro.test.ts`). Слот
  `unshown` допустим только для `form-success`; полноту рендера секций проверяет `sectionFaults`.

## Тема, движение и остров предпочтений

- Тема управляется `prefers-color-scheme` и `data-theme="light|dark"` на `<html>` (`color-scheme`
  задаёт только `tokens.css`); движение — `data-motion` (`reduced`, `full` или системное без
  атрибута). Межстраничные переходы работают на CSS `@view-transition` под `motion:`, без
  `<ClientRouter/>`. Компонентам запрещено знать тему напрямую (`dark:`, `data-theme`,
  `prefers-color-scheme`, `light-dark()` валят ESLint).
- Поля `THEME` и `MOTION` (`shared/config/site.ts`) включают дефолтную тему и переключатели
  (`ThemeToggle` в шапке, `MotionToggle` с `data-motion-set` на страницах с петлями). Выбор хранится
  в `localStorage` (`theme`, `motion`) без cookie.
- Инлайн-остров `features/preferences/ui/preferences-init` (`data-island="preferences"` в `<head>`,
  исключён в `.prettierignore`) выставляет атрибуты до первой отрисовки, синхронизирует
  `aria-pressed` кнопок (`[data-theme-toggle]`, `[data-motion-set]`) и BFCache, останавливает или
  перезапускает `video[loop]`. При изменении тела скрипта обновляются его `hash` и `budget` в
  `ISLANDS`.

## Scoped `<style>`

Разрешён только для раскладки (grid, позиционирование, показ/скрытие), собирается внешним файлом
под общую CSP (rule `render-safety`). Цвета, `var(--…)`, числа в типографике/отступах/радиусах/рамках,
`color-scheme` и свойства движения/анимации в `<style>` запрещены ESLint.

## Картинки и ролики

- Сырые `<img>` и `<video>` разрешены только внутри `shared/ui/media` (ESLint); `data:`-URL
  запрещены; `image.responsiveStyles` и `image.layout` Astro выключены. Декоративная миниатюра рядом
  со ссылкой носит `alt=""`, содержательная — осмысленный `alt`.
- **Мастера контента** — `<Picture>` (`astro:assets`): `formats={['avif']}`,
  `fallbackFormat="webp"`, явные `width`/`height`, `densities` или `widths` + `SLOT_SIZES`
  (`virtual:slot-sizes` вычисляет ширины контейнеров из `tokens.css`). Обложка статьи в `<figure>`
  над `h1` — кандидат в LCP (`loading="eager"`, `fetchpriority="high"`), остальные — `lazy` +
  `decoding="async"`.
- **Готовые файлы ДС** — `ArtPicture` (`shared/ui/media`): AVIF + WebP без пережатия, отдельный кадр
  телефона до `tablet`, приоритет по пропу `lcp`.
- **Ролик-петля** — `LoopVideo` (`shared/ui/media`): один ролик с постером на все ширины, без звука,
  `loading="lazy"`, `preload="none"`, `<source>` под `(prefers-reduced-motion: no-preference)`; при
  `lcp` предзагружается постер (`fetchpriority="high"`).

## 0 JS по умолчанию

Директивы `client:*` запрещены. Любой исполняемый скрипт обязан иметь строку в реестре `ISLANDS`
(`shared/config/islands.ts`): `basis`, `pages`, `budget` (brotli с запасом 10 % вверх до 25 Б),
`hash` (инлайн в `<head>`) или `file` (модуль Astro), `markup` и `sources` (из них
`scripts/lib/site-policy.mjs` строит CSP; внешние ресурсы вне островов — только через
`RESOURCE_ORIGINS`). Единственная точка аналитики — `app/analytics` (`metrika.astro` +
`consent-banner.astro` по блоку `cookie-banner` в потоке сразу после skip-link): активна только при
непустом `METRIKA_ID`, показывает равные кнопки «Принять»/«Отклонить», хранит выбор в `localStorage`
(`consent`, 1 год) и грузит `tag.js` через `requestIdleCallback` строго после «Принять».

## Где что

| что | где |
|---|---|
| документ-шелл, токены, шрифты, аналитика | `app/layouts/document.astro`, `app/styles/{tokens,index}.css`, `app/styles/fonts.ts`, `app/analytics` |
| примитивы страницы и медиа | `shared/ui/{section,heading,term-list,media,action,card}` |
| блоки каталога и каркас (`header`, `footer`, `breadcrumbs`) | `widgets/<block-id>` (`model/block.ts`, `ui/<block-id>.astro`) |
| предпочтения темы и движения | `features/preferences` (`PreferencesInit`, `ThemeToggle`, `MotionToggle`) |
