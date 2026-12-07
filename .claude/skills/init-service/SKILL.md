---
name: init-service
description: Оркестратор онбординга форка seo-frontend-template — ведёт путь форк → привязка к слою страницы site/<surface>/ и пакету дизайна из соседнего <org>/strategy (проектируются там через /design-deep-dive) и локальному снимку ./strategy/ → стек (/stack-deep-dive) → /de-template → /scaffold своих страниц, блоков и коллекций → защита remote template с no_push. Применяй на свежем форке (pnpm check:identity красный — имя пакета шаблона, демо-идентичность и демо-факты оператора на месте) и когда спрашивают, как превратить шаблон в свой сайт.
---

# Skill: init-service (онбординг-оркестратор)

Дирижёр пути «форк шаблона → свой сайт». Не проектирует и не генерирует файлы сам — **ведёт по
этапам и передаёт управление** специализированным скиллам до самостоятельного проекта без следов
лица шаблона.

Путь для человека описан в `docs/getting-started.md`; этот скилл его исполняет.

## Когда применять

- «/init-service», «онбординг», «развернул форк, что дальше»
- Свежий форк — `pnpm check:identity` красный: в файлах форка остаётся лицо шаблона (имя пакета,
  `SITE_NAME` и профили в `src/shared/config/site.ts`, бриф и демо-факты оператора в `strategy/`,
  иконки и превью в `public/`, демо-записи коллекций и `content/redirects.yaml`)

## Когда НЕ применять

- Проект уже развёрнут (`pnpm check:identity` зелёный) — штатная работа через `/smartdev`
- Канонический репозиторий шаблона (`origin` — `stit-core/seo-frontend-template`) — никогда
- Нужно добавить страницу или коллекцию в готовый проект — `/scaffold`; написать запись — `/content`

## Pre-flight

- [ ] Репо не канон шаблона (`origin` ведёт на `<org>/site`, форк через Gitea **Use this template**)
- [ ] `pnpm install` и `pnpm prepare` (git-хуки lefthook) выполнены
- [ ] `pnpm dev` открывается на `http://localhost:4321` (остановка демона: `pnpm astro dev stop`)

Если что-то не готово — подскажи шаг 0 из `docs/getting-started.md` и остановись.

## Этапы (выполнять строго по порядку)

### 1. Привязаться к слою страницы в `<org>/strategy` и снимку `./strategy/`

Для поверхностей рода `site` и `landing` (`web-kind: site | landing`) соседний
`business-strategy-template` **не создаёт** FSD-карту `fsd/<surface>/` — вход сайта образуют слой
страницы и пакет дизайна:

- Проверить соседнюю рабочую копию `../strategy` (или `strategy-path`) и наличие артефактов продукта
  в `docs/projects/<slug>/`:
  - слой страницы `site/<surface>/` (`site-brief.yaml`, `site-map.yaml`, `plans/<page>.yaml`,
    `copy/<page>*.yaml`);
  - факты и голос `facts*.yaml`, `voice*.yaml`;
  - пакет дизайна `design/` и `design/<surface>/` с манифестом готовности `ready.yaml`.
- Если проект ведётся со `strategy`, но `site/<surface>/` там ещё не заведён — направь пользователя
  спроектировать слой страницы и дизайн в `<org>/strategy` (`/design-deep-dive`) и вернуться. Если
  сайт ведётся автономно без `../strategy`, данные проекта заполняются в той же форме прямо в
  локальном снимке `./strategy/`.
- Записать `project-slug`, `strategy-path` (по умолчанию `../strategy`) и `surface` в паспорт
  сервиса `docs/stack/service.md`.

### 2. Спроектировать стек → `/stack-deep-dive`

- Скопировать нужные `docs/stack/_templates/*.md` → `docs/stack/*.md` (10 обязательных; `api` и
  `analytics` — по ответам первой волны).
- Пройти `/stack-deep-dive` волнами поверх дефолтов шаблона.
- Гейт этапа: `pnpm check:stack --stable` зелёный, открытых `**blocker**` в `state/` нет.

### 3. Развернуть фундамент → `/de-template`

Гейт перед запуском: `pnpm check:stack --stable` зелёный; единицы первого разворота из
`site/<surface>/` и `design/<surface>/ready.yaml` готовы (`ready: true`) и лежат в снимке
`./strategy/`; нет открытых `**blocker**`.

`/de-template` переименовывает пакет, обновляет `README.md`, подставляет идентичность сайта,
реальные реквизиты оператора и политику ПДн (без `example: true`), обновляет тексты страниц и
редиректы, вычищает лишнюю часть reference-набора и удаляет одноразовые файлы онбординга.

### 4. Свои страницы, блоки и коллекции → `/scaffold`

По снимку `./strategy/` (`site/<surface>/site-map.yaml`, `plans/<page>.yaml`, `copy/<page>*.yaml`)
и манифесту `design/<surface>/ready.yaml`:

- `collections[]` из `site-map.yaml` и `docs/stack/content.md` → `/scaffold collection` (сущности
  без коллекций — вручную по rule `fsd-architecture`);
- блоки из `plans/<page>.yaml`, которых ещё нет в `src/widgets/`, → `/scaffold block`;
- страницы из `site-map.yaml` (у лендинга без карты — из `plans/*.yaml`) → `/scaffold page`;
- сценарии форм/интерактива и служебные маршруты из `docs/stack/{routing,rendering,api}.md` →
  `/scaffold feature` и `/scaffold route`.

После каждого артефакта — `pnpm typecheck && pnpm lint && pnpm steiger` зелёные.

### 5. Наполнить, защитить remote шаблона и выпустить

- Подключить remote канонического шаблона без тегов и с запретом push (чтобы случайный push проекта
  не ушёл в шаблон, а обновления обвязки подтягивались через `/upgrade` и `pnpm template:update`):
  ```bash
  git remote get-url template >/dev/null 2>&1 ||
    git remote add --no-tags template git@git.stit.tech:stit-core/seo-frontend-template.git
  git remote set-url --push template no_push
  git remote get-url --push template   # обязано вывести: no_push
  ```
- Первые записи коллекций — `/content`
- Полный гейт (включая живой HTTP-рантайм) — `pnpm check`
- Проверка выдачи и доступности ботам — `/seo-audit`
- Образ в реестр и handoff в хаб `<org>/infra` — `/release`

## Границы

Скилл только оркестрирует этапы: слой страницы и дизайн проектируются в `<org>/strategy`
(`/design-deep-dive`), стек — в `/stack-deep-dive`, фундамент разворачивает `/de-template`.

- `/de-template` запускается только после зелёного гейта этапа 3: `src/` не пишется вслепую до
  заполнения артефактов.
- Reference-набор удаляется после проектирования своих страниц: до этого он служит живым образцом.
