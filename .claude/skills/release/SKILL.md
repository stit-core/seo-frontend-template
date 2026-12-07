---
name: release
description: Выпустить новую версию сайта — прогнать браузерный E2E и аудит зависимостей, собрать Node-образ, принять живой контейнер и чистоту его логов (pnpm accept:image), запушить в реестр под тегом vX.Y.Z, убрать временные артефакты и напечатать handoff для хаба <org>/infra (make bump SVC=site). Применяй, когда просят выпустить или запушить новую версию сайта.
---

# Skill: release

Канонический выпуск релиза сайта. **Граница ответственности этого репо: код → проверенный образ в
реестре. На этом СТОП.** Выкатка через хаб выполняется в `<org>/infra`
(`make bump SVC=site TAG=vX.Y.Z` записывает `SITE_TAG` в `.env` на VPS, пересоздаёт контейнер и ждёт
`healthy`, при сбое откатывает тег; следом — `make accept SVC=site` и проверка `make logs SVC=site`).
Деплой-команды чужих репо и ручные правки по SSH отсюда запрещены.

**Один образ на все среды.** Сборка печёт плейсхолдер `https://__site_origin__`, контейнер штампует
`SITE_URL` при старте — образ для staging и prod один и тот же (`docs/reference/deployment.md`).
Путь в реестре и `infra-svc` берутся из паспорта `docs/stack/service.md § Идентичность`.

## Когда применять

- «Релизим v1.2.3», «запушь новую версию», «/release»
- После закрытой задачи и зелёного `pnpm check`, когда пользователь подтвердил выпуск

## Когда НЕ применять

- «Собери образ локально посмотреть» → `docker build -f docker/Dockerfile -t site-local .` (с уборкой `docker rmi site-local` после проверки)
- Ветка не `main` — **СТОП**
- Пользователь не дал явного подтверждения на тег и пуш — **СТОП**, сначала спроси

## Pre-flight

- [ ] Пользователь явно подтвердил выпуск (тег и пуш в реестр видны снаружи)
- [ ] Ветка `main`, рабочее дерево чистое, мёртвых хвостов и закрытых планов не осталось
- [ ] Полный `pnpm check` зелёный (включая живой HTTP-набор `test:http`). Нет — **СТОП**, чинить до первопричины
- [ ] Версия `vX.Y.Z` названа пользователем (semver по уровню изменений)
- [ ] Ресурсные лимиты согласованы: `NODE_OPTIONS` в образе/окружении соответствует явному `mem_limit` контейнера в хабе `<org>/infra` (на VPS стандарт памяти — `zram` `zstd`)
- [ ] Оператор авторизован в реестре (`docker login <host>` выполняется человеком вне сессии)

## Шаги

1. **Браузерный набор** — обязателен перед релизом (использует Chromium и WebKit Playwright):

   ```bash
   pnpm test:e2e
   ```

   Поднимает prod-сборку как в контейнере на свободных портах и проверяет профили десктопа и
   телефона: axe (WCAG 2.2 AA) в обеих темах на всех страницах сборки, `404` и ответе формы с
   ошибками; геометрию вёрстки на 320 px и зуме 200 %, цели касания ≥ 44 px, `forced-colors`;
   переходы страниц при сокращённом движении; ролик-петлю в Chromium и WebKit; выбор темы; согласие
   со счётчиком; отправку формы без JS и отсутствие нарушений CSP в консоли. Просмотри сохранённые
   кадры шаблонов в `test-results/frames/<профиль>/`.

2. **Аудит зависимостей** по всему lockfile (включая пакеты фреймворка и адаптера, которые сборка
   встраивает в `dist/server`):

   ```bash
   pnpm audit --audit-level=high
   ```

   Ненулевой код блокирует релиз: обнови пакет по `docs/stack/dependencies.md § Обновления` и повтори
   проверки либо (если патча нет и уязвимость не эксплуатируется в этом сайте) задокументируй
   причину в `auditConfig.ignoreGhsas` файла `pnpm-workspace.yaml`.

3. **Сборка образа:**

   ```bash
   docker build -f docker/Dockerfile --secret id=npmrc,src="$HOME/.npmrc" \
     -t <registry>/<org>/site:vX.Y.Z .
   ```

   Флаг `-f docker/Dockerfile` обязателен; если файла `~/.npmrc` у оператора нет — убери `--secret`.

4. **Приёмка живого образа и чистоты логов:**

   ```bash
   pnpm accept:image <registry>/<org>/site:vX.Y.Z
   ```

   Проверяет бюджет размера образа (≤ 255 МБ), быстрый отказ без `SITE_URL` за 20 с, штамповку
   `dist/client` без остатков плейсхолдера, статусы страниц и `404`, canonical, CSP, `robots.txt`,
   `sitemap.xml` и фиды на runtime origin, единую форму адреса (`301` со слеша, `//` и
   `/index.html`, `404` на `%2F`), устойчивость процесса на `TRACE` (`400`, следом `/healthz` →
   `200`), контур staging (`ROBOTS_POLICY=noindex`), чистый дренаж по `SIGTERM` быстрее
   `SHUTDOWN_TIMEOUT_MS` и отсутствие неожиданных `WARN` / `ERROR` в JSON-логах контейнера.

5. **Тег в git** (после явного подтверждения): `git tag -a vX.Y.Z -m "vX.Y.Z" && git push origin main vX.Y.Z`.

6. **Публикация образа в реестр:** `docker push <registry>/<org>/site:vX.Y.Z`.

7. **Снимок карты сайта до выкатки** (для диффа IndexNow на шаге 9; пропускается на первом выкате и
   в проектах без `INDEXNOW_KEY`):

   ```bash
   curl -fsS https://<domain>/sitemap.xml -o "${TMPDIR:-/tmp}/sitemap-before.xml"
   ```

8. **Блок `INFRA HANDOFF`** — напечатать для хаба `<org>/infra` (применяется по канону
   `../infra/docs/reference/ecosystem.md § Handoff-блок релиза`):

   ```text
   === INFRA HANDOFF · <org>/site vX.Y.Z ===
   WHAT:    новый образ <registry>/<org>/site:vX.Y.Z
   ACTION:  в <org>/infra: make bump SVC=site TAG=vX.Y.Z && make accept SVC=site && make logs SVC=site
   ENV:     <новые или снятые ключи из .env.example и docs/stack/config.md; иначе "—">
   AI-BOTS: <AI_BOTS_POLICY из src/shared/config/site.ts>, реестр <первые 12 знаков CRAWLERS_SHA256 из scripts/lib/site-policy.mjs>
   PROXY:   <новые требования из docs/reference/infra-handoff.md (лимиты, заголовки, mem_limit); иначе "—">
   RISK:    <риски отката и совместимости; иначе "—">
   ===
   ```

   Для первого релиза сайта на среде укажи полный маршрут канона хаба: DNS `www` и Docker Engine ≥ 25
   (`make doctor`) → секция `site` в `.env` на VPS (на не-прод среде — замок `STAGING_BASIC_AUTH_USERS`
   и `make deploy` до включения профиля) → профиль `site` в `COMPOSE_PROFILES` →
   `make bump SVC=site TAG=vX.Y.Z` → `make accept SVC=site` и проверка `make logs SVC=site` без тихих
   `WARN`, `ERROR` и ретраев. При смене версии `crawlers.yaml` в хабе также выполняются
   `make bots-sources`, `make ship` и `make allowlist`.

9. **После выкатки и уборка:**
   - Прогнать `/seo-audit` по прод-домену и убедиться в чистоте логов сервиса в хабе
     (`make logs SVC=site` без `WARN` и `ERROR`).
   - Отправить дифф изменённых URL в IndexNow (если задан ключ) и удалить временный файл карты:
     ```bash
     pnpm indexnow https://<domain> "${TMPDIR:-/tmp}/sitemap-before.xml" --key <ключ>
     pnpm indexnow https://<domain> "${TMPDIR:-/tmp}/sitemap-before.xml" --key <ключ> --send
     rm -f "${TMPDIR:-/tmp}/sitemap-before.xml"
     ```

## Контрольные чек-листы релиза

### SEO и живой домен

1. `pnpm check` и `pnpm test:e2e` зелёные, бюджеты `pnpm size` соблюдены, дифф `robots.txt` и
   `sitemap.xml` просмотрен.
2. После деплоя: `/` отдаёт `200` без `X-Robots-Tag: noindex`; `/robots.txt` открыт (`Allow: /`,
   `Clean-param`, группы ИИ-ботов по `AI_BOTS_POLICY`, абсолютный `Sitemap:`); `/sitemap.xml`
   содержит все индексируемые URL на прод-домене; несуществующий путь отдаёт честный `404`;
   `http://`, `www.` и неканонические суффиксы (`/about/`, `/about/index.html`) ведут одним `301`/`308`
   на канон.
3. Исходный HTML и внешние валидаторы (Rich Results Test, Schema Markup Validator, микроразметка
   Яндекса, PageSpeed Insights mobile) без ошибок.
4. Разово на проект оператором настроены Google Search Console, Яндекс Вебмастер («Рендеринг
   страниц JavaScript» — запрещён, `Clean-param` сверен с `CLEAN_PARAMS`), Яндекс Бизнес (при наличии
   адреса), Bing Webmaster Tools и цели/сегменты Метрики.

### Юридический чек-лист (152-ФЗ, при наличии форм)

- [ ] Политика ПДн — согласованный текст проекта (copy deck `privacy`), в `strategy/facts*.yaml` не
      осталось `example: true`, реквизиты оператора (название, ИНН, адрес, почта) реальные.
- [ ] Факт даты редакции политики (`binds: [date]`) обновлён при изменении текста (подписывает
      `consent_version` заявки).
- [ ] Галочка согласия не предустановлена, проверяется на сервере, рядом ссылка на политику.
- [ ] Канал доставки хранит ПДн в РФ, тело заявки не логируется, уведомление в РКН подано, на edge
      включён rate-limit для `POST /api/contact`.

## Что НЕ делать

- ❌ Запускать деплой-команды чужих репо (`make bump`, `make ship`, `ssh`) отсюда
- ❌ Выпускать плавающие теги `:latest` / `:edge` (только `vX.Y.Z`)
- ❌ Ставить тег при красном `pnpm check`, `pnpm test:e2e`, `pnpm audit` или `pnpm accept:image`
- ❌ Запекать `SITE_URL` в `build-arg` образа (нарушает переносимость между средами)
- ❌ Отправлять `pnpm indexnow --send` на повторных релизах без снимка `sitemap-before.xml` и оставлять временные файлы после завершения
