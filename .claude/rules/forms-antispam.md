---
description: Форма обратной связи без JavaScript — PRG-303, антиспам-лестница (origin-check, лимит и тип тела, honeypot, схема с согласием literal(true), rate-limit на edge), доставка с ретраями и записью согласия, без PII в логах.
paths: ["src/features/lead-form/**", "src/pages/api/**", "src/pages/_contacts/**", "src/pages/_privacy/**", "src/shared/antispam/**", "e2e/http/forms.spec.ts", "e2e/browser/forms.spec.ts", "e2e/form-stub.mjs"]
---

# Формы и антиспам

Форма работает **без JavaScript**: браузер отправляет нативный `POST` на `/api/contact`, сервер
отвечает редиректом или HTML-страницей (клиентский остров формы не заводится). Движок
`features/lead-form` строит поля по набору `lead-forms.yaml` из `form.ref` плана (порядок, виды
полей, `minority-rule`, `one_of_required`, скрытые `form_id` и `page_url`, каналы связи по фактам
бизнеса; несовместимые с режимом без JS опции роняют сборку).

## Маршруты и ответы

- Страница с формой (`/contacts`, `/<lang>/contacts`) — prerendered; обработчик
  `src/pages/api/contact.astro` — on-demand **страница** (`prerender = false`) с белым списком форм
  `formsOf` (неизвестная пара `form_id` / `page_url` → `400`).
- **Успех (PRG):** `303` только с заголовком `Location` на `form.thank_you_page` своей локали
  (`noindex`, вне `sitemap.xml`).
- **Ошибка валидации (`200`) и сбой канала (`500`):** рендерят каркас страницы формы, `seo.h1` и
  только секцию самой формы с сохранёнными полями, `<title>` с префиксом `«Ошибка: »`, сводку
  `role="alert"` с `tabindex="-1"` и `autofocus` (единственное разрешённое ESLint место `autofocus`)
  и `aria-invalid`/`aria-describedby` (все `id` изолированы префиксом секции).
- **Ранний отказ до разбора полей:** короткий текст из словаря `refusal.*` на языке `Referer`
  (`403`, `400`, `413`); `GET /api/contact` → `303` на страницу формы языка `Referer`. Все ответы и
  отказы обработчика несут `Cache-Control: private, no-store` и `noindex`.

## Антиспам-лестница (порядок ступеней обязателен)

Ступени 1–3 реализованы в `shared/antispam` (`isTrustedOrigin`, `isTooLarge`, `readForm`, `isTrapped`):

1. **Origin-check** (`security.checkOrigin: false` в `astro.config.ts`, так как за TLS-прокси адаптер
   видит `http://`): `Origin` (при отсутствии — `Referer`) обязан совпадать с `SITE_URL` или URL
   запроса; пустой или чужой → `403`.
2. **Размер и формат тела**: `Content-Length > 64 КБ` → `413` до чтения в память (для chunked-запросов
   стоит потолок `bodySizeLimit: 1 МБ` адаптера и лимит `form-body-limit` на Traefik). Неверный
   `Content-Type` или битое тело → `400` с `warn` в логе без отправки в Sentry.
3. **Honeypot**: заполненное поле `company-website` (`lead-forms.yaml`) → неотличимый от успеха `303`
   без вызова канала доставки.
4. **Zod-схема набора** (`features/lead-form/model/schema.ts`): бюджеты полей, `one_of_required` и
   серверная проверка галочки согласия `literal(true)` (152-ФЗ ст. 9 ч. 1).
5. **Rate-limit на edge**: обязательное правило Traefik из `docs/reference/infra-handoff.md § Edge`
   (в памяти Node-процесса лимитер не хранится).

## Доставка и персональные данные (152-ФЗ)

- Один канал `FORM_DELIVERY=smtp|backend`, 3 попытки с паузами (`nodemailer` грузится динамически
  только для `smtp`); ненастроенный канал даёт честный `500` при отправке, не блокируя старт сайта.
- С заявкой передаётся запись согласия (`consent_version` из факта даты страницы `privacy`,
  `consent_at`, `page_url`, `form_id`, `marketing_consent`) и рекламные метки из query `Referer`.
- **Тело заявки и query `Referer` никогда не логируются**: `log()` пишет только `evt: contact`,
  исход, канал, число попыток и `rid`; Sentry получает только исключение доставки.
- Галочка согласия никогда не предустановлена (отдельная цель — отдельная галочка); оператор в
  `strategy/facts*.yaml` обязан быть реальным (без `example: true`), хранение заявок — строго в РФ.
