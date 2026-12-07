# Быстрый путь от форка к своему сайту

> `[META]` Этот файл — **для потребителя шаблона**. `/de-template` удаляет его при развороте форка в проект.

## Что это

Шаблон индексируемого сайта стандарта `stit-core`: Astro 7 с Node-адаптером (`output: 'static'`),
страницы из блоков по планам и copy deck локального снимка `./strategy/`, записи коллекций —
Markdown в git, клиентский JS — только острова по реестру `ISLANDS`, один Docker-образ на все среды.
Весь индексируемый контент отдаётся первым HTML-ответом. Кабинет за логином — соседний шаблон
`spa-frontend-template`.

Форк клонируется во вложенную папку корня проекта `~/git/<org>/site` (рядом с `../strategy` и
`../infra`). Слой страницы сайта (`site/<surface>/`) и пакет дизайна (`design/`,
`design/<surface>/ready.yaml`) проектируются до кода в `<org>/strategy`, после чего агент
(`Claude Code, Codex, Antigravity`) работает здесь из корня проекта или прямым заходом в `site/`.
Карта соседей и флоу — [`reference/ecosystem.md`](./reference/ecosystem.md).

## Маршрут онбординга

```text
0. Use this template в Gitea → клон в ~/git/<org>/site → remote template (no_push) → pnpm install
1. /smartdev          → сводка состояния репо, планов и версии обвязки шаблона
2. /init-service      → оркестратор онбординга:
   ├─ привязка к слою страницы site/<surface>/ и дизайну из ../strategy (или работа в ./strategy/)
   ├─ /stack-deep-dive → платформа: docs/stack/*.md до status: stable
   ├─ гейт: стек stable + снимок ./strategy/ готов + state чист
   ├─ /de-template    → идентичность, реквизиты оператора и политика ПДн, прунинг reference-набора
   └─ /scaffold       → свои страницы, коллекции, блоки, фичи и маршруты
3. /content           → первые записи коллекций
4. pnpm check         → полный гейт
5. /seo-audit         → проверка выдачи, живого рантайма и доступности для ботов
6. /release           → образ в реестр → выкатка через хаб <org>/infra (make bump SVC=site)
```

## Шаг 0: подготовка

Подключите remote шаблона без его тегов и сразу закройте в него push, чтобы случайный push проекта
не ушёл в канонический шаблон и его публичное зеркало:

```bash
git remote add --no-tags template git@git.stit.tech:stit-core/seo-frontend-template.git
git remote set-url --push template no_push
```

Установите зависимости и поднимите dev-сервер:

```bash
nvm use                   # Node 24
npm i -g pnpm@10          # точную версию из packageManager pnpm подтянет сам
pnpm install
pnpm prepare              # git-хуки lefthook
pnpm dev                  # http://localhost:4321 (остановка демона Astro 7: pnpm astro dev stop)
```

Локальная проверка prod-сборки со штамповкой `SITE_URL` и серверной обёрткой — точно как в контейнере:

```bash
pnpm build
DIST_DIR=dist SITE_URL=http://localhost:3000 sh docker/entrypoint.sh pnpm start
```

## Шаг 1: `/smartdev`

Покажет ветку, активные планы, версию обвязки шаблона (`.template/version`), статус `docs/stack/*.md`
и наличие снимка `./strategy/`. На свежем форке направит в `/init-service`.

## Шаг 2: `/init-service`

Оркестратор проводит форк через четыре этапа:

1. **Привязка к `<org>/strategy` и снимку `./strategy/`.** Для сайтов и лендингов
   (`web-kind: site | landing`) `strategy` не создаёт FSD-карту `fsd/<surface>/` — вход сайта
   образуют слой страницы `docs/projects/<slug>/site/<surface>/` (`site-brief.yaml`,
   `site-map.yaml`, `plans/<page>.yaml`, `copy/<page>*.yaml`), факты и голос (`facts*.yaml`,
   `voice*.yaml`) и пакет дизайна (`design/`, `design/<surface>/ready.yaml`), спроектированные там
   скиллом `/design-deep-dive`. В паспорт сервиса `docs/stack/service.md` записываются
   `project-slug`, `strategy-path` (по умолчанию `../strategy`) и `surface`; сборка читает локальный
   снимок `./strategy/` (при автономной работе без `../strategy` файлы ведутся в той же форме прямо
   в `./strategy/`).
2. **`/stack-deep-dive`.** Волнами заполняет `docs/stack/*.md` поверх дефолтов шаблона: имя и
   реестр образов, источник контента и коллекции, маршруты и режимы, канонический хост и бренд,
   канал формы, runtime env — до зелёного `pnpm check:stack --stable`.
3. **`/de-template`.** Переименовывает пакет, подставляет идентичность сайта, реальные реквизиты
   оператора и текст политики обработки ПДн (без них разворот останавливается), обновляет тексты
   стартовых страниц и редиректы, вычищает лишнюю часть reference-набора (с блогом или без) и
   одноразовые файлы онбординга до чистого `pnpm check:identity`.
4. **`/scaffold`.** По `site-map.yaml`, `plans/<page>.yaml` и `ready.yaml` создаёт страницы
   (`page`), коллекции (`collection`), недостающие блоки каталога (`block`), фичи (`feature`) и
   служебные маршруты (`route`).

## Шаг 3: контент и гейт

```bash
/content              # запись по канону: бюджеты сниппета, translationKey, обложка
pnpm check:content    # схема, даты, тело без скрытой разметки, ссылки, переводы, redirects.yaml
pnpm check            # полный гейт до push (состав: .claude/rules/tests-pipeline.md § Gate)
```

Черновик (`draft: true`) виден только в `astro dev`: в прод-сборку он не попадает.

## Шаг 4: выпуск

```bash
/seo-audit            # build + seo:check + HTTP-набор + curl по домену + GEO-проба
/release              # test:e2e, pnpm audit, образ, pnpm accept:image, тег, пуш, handoff в <org>/infra
```

Требования образа к среде, Traefik и CrowdSec описаны в
[`reference/infra-handoff.md`](./reference/infra-handoff.md). Первый релиз на среде выкатывается по
канону хаба (`../infra/docs/reference/ecosystem.md § Handoff-блок релиза`).

## Когда что-то идёт не так

- **`/smartdev`** — покажет состояние репо и следующий шаг.
- **Стек или слой страницы не готовы** → `/stack-deep-dive` здесь; слой страницы и пакет дизайна —
  `/design-deep-dive` в `<org>/strategy`.
- **Reference-набор мешает** → удаляется скиллом `/de-template` (режимы — `references/prune.md`).
- **Нужно подтянуть обновления обвязки шаблона** → `/upgrade` (`pnpm template:update`).
- **Страница не в выдаче или режется ботам** → `/seo-audit`.
