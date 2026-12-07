---
name: de-template
description: Развернуть форк seo-frontend-template в самостоятельный сайт по stable-артефактам (локальный docs/stack, слой страницы site/<surface>/ и пакет дизайна design/ из соседнего <org>/strategy в снимке ./strategy/) — переименовать пакет, подставить идентичность сайта и реквизиты оператора в политику ПДн, переписать README, вычистить демо-контент, лишнюю часть reference-набора и одноразовые файлы онбординга. Применяй один раз на форке, когда стек stable, а единицы первого разворота готовы в ./strategy/, или когда /init-service доходит до этапа 3. На каноническом репозитории шаблона не запускается.
---

# Skill: de-template (движок развёртывания)

Превращает форк в самостоятельный сайт без следов лица `seo-frontend-template`. Читает
**stable**-артефакты платформы `docs/stack/*.md` (секции `Generates`) и данные проекта из локального
снимка `./strategy/` — слой страницы `site/<surface>/` (`site-brief.yaml`, `site-map.yaml`,
`plans/<page>.yaml`, `copy/<page>*.yaml`), факты и голос (`facts*.yaml`, `voice*.yaml`) и пакет
дизайна (`design/`, `design/<surface>/ready.yaml`) из соседней рабочей копии `<org>/strategy`
(резолв — паспорт `docs/stack/service.md`, по умолчанию `../strategy`).

Запускается **один раз** на форке. Финал — зелёный `pnpm check` и чистый `pnpm check:identity`.

## Когда применять

- «/de-template», «разверни фундамент», «сделай из шаблона свой сайт»
- `/init-service` дошёл до этапа 3 (стек `stable` + снимок `./strategy/` готов)

## Когда НЕ применять

- Стек не `stable` или слой страницы с дизайном не готовы — сначала `/stack-deep-dive` здесь и
  `/design-deep-dive` в `<org>/strategy`
- Проект уже развёрнут (`pnpm check:identity` зелёный, демо-фактов оператора нет) — штатная работа
  через `/smartdev`
- **Канонический репозиторий шаблона** — никогда (пункт 1 гейта ниже)

## Гейт входа (проверить ДО любых правок)

1. **Не канонический шаблон.** Если `pnpm check:identity` определяет репо как канон (`origin` —
   `stit-core/seo-frontend-template`, `scripts/lib/template.mjs`) → **СТОП**: разворот выполняется
   только в форке `<org>/site`.

2. **Стек, слой страницы и пакет дизайна готовы.** Все обязательные и заведённые условные kinds в
   `docs/stack/` имеют `status: stable` и решения без заглушек:
   ```bash
   pnpm check:stack --stable
   ```
   Красный — **СТОП**, вернуться к `/stack-deep-dive`.
   Слой страницы и дизайн: при работе со `strategy` в `<strategy-path>/docs/projects/<slug>/`
   существуют `site/<surface>/` (`site-brief.yaml`, `site-map.yaml`, `plans/`, `copy/`),
   `facts*.yaml`, `voice*.yaml` и `design/` с `design/<surface>/ready.yaml` (`ready: true` у единиц
   первого разворота), а их снимок лежит в `./strategy/` (при работе без `../strategy` — заполнены в
   той же форме прямо в `./strategy/`).

3. **State чист:**
   ```bash
   grep -RlE '\*\*blocker:?\*\*' .claude/skills/stack-deep-dive/state/ 2>/dev/null \
     && echo "STOP: открытые blocker'ы в state — закрой сначала" || echo "OK"
   ```

4. **Реквизиты оператора персональных данных.** Убедись, что известны четыре обязательных значения
   (152-ФЗ): название юрлица (или ФИО ИП), ИНН, адрес и почта для обращений по ПДн. Они записываются
   в `strategy/facts*.yaml` и выводятся в политике ПДн и подвале. Если реквизитов нет — **СТОП**:
   сайт с формой без реального оператора не разворачивается. Демо-факты шаблона помечены
   `example: true`:
   ```bash
   grep -n 'example: true' strategy/facts*.yaml && echo "STOP: замените демо-факты оператора"
   ```

5. **Режим прунинга.** Спроси одним вопросом: сайт **с блогом** (коллекция `post` остаётся,
   демо-записи заменяются своими) или **без блога** (коллекция и её маршруты удаляются целиком).
   Чек-листы — `references/prune.md`.

## Этап A — детерминированная механика

Каждый шаг выполняется с проверкой диффа и удалением старых демо-хвостов тем же проходом.

### A.1 Имя пакета

Источник: `docs/stack/service.md § Идентичность` (`scope`).

```bash
NEW_NAME=<scope из service.md>
git grep -lF '@stit/seo-frontend-template' -- ':!.claude' ':!.agents' \
  | xargs sed -i "s|@stit/seo-frontend-template|$NEW_NAME|g"
```

Скиллы `.claude/skills/**` и `.agents/skills/**` исключены: одноразовые скиллы онбординга удаляются
целиком на шаге A.10. Проверь `head -3 package.json`.

### A.2 Идентичность сайта и облик → `src/shared/config/site.ts`, `src/app/styles/`

Источник: `seo.md`, `service.md`, `styling.md`, `analytics.md` и пакет дизайна `design/`.

| поле | чем заменить |
|---|---|
| `SITE_NAME` | бренд из `seo.md` / `site-brief.yaml` |
| `SITE_SAME_AS` | профили организации (ссылка на репо шаблона убирается) |
| `SITE_LOGO_PATH` | логотип из `public/` |
| `THEME` | тема по умолчанию и переключатель из `styling.md` и `site-brief.yaml` |
| `METRIKA_ID` | id счётчика из `analytics.md` (нет счётчика — `''`) |
| `SITE_VERIFICATION` | токены Search Console и Вебмастера (нет — `''`) |
| `AI_BOTS_POLICY` | режим ИИ-ботов из `seo.md § robots-политика` (дефолт `allow-all`) |
| `CLEAN_PARAMS` | рекламные метки + свои служебные параметры из `seo.md § robots-политика` |
| `OG_DEFAULT_IMAGE` | путь и размеры своей социальной карточки |

При наличии производного файла токенов ДС (`system.tokens.css`) и шрифтов в пакете дизайна —
обновить `src/app/styles/tokens.css`, `src/app/styles/fonts.ts` и бюджет шрифтов в
`.size-limit.cjs`.

### A.3 Политика ПДн → `strategy/site/<surface>/copy/privacy.yaml`

Текст политики живёт в copy deck страницы `privacy`, оператор — факт из `strategy/facts*.yaml`
(`legal.operator_ref` плана `plans/privacy.yaml`), дата редакции — связанный факт даты
(`binds: [date]`), которым подписывается запись согласия заявки. Со `strategy` файлы приходят
снимком, без неё — правятся в той же форме на месте. Сверь текст с реальным процессом (состав
данных, канал хранения в РФ, сроки). Напомни пользователю вне репо согласовать текст с юристом и
подать уведомление в РКН.

### A.4 Реквизиты организации → `strategy/facts*.yaml`

Источник: `seo.md § Структурированные данные` и факты продукта. Оператор, почта, телефон, адрес и
часы работы — факты с `machine` на всех языках сайта (одинаковые `id`), без `example: true`.
Видимые контакты на странице и `LocalBusiness` в JSON-LD обязаны совпадать: если физического офиса с
приёмом нет — убери адрес и часы из фактов и секции контактов, а `LocalBusiness` — из
`structured_data` плана `plans/contacts.yaml`. Имя организации в разметке — `SITE_NAME`,
`legalName` — факт `legal.operator_ref`.

### A.5 Социальная карточка и иконки → `public/`

`og-default.png` (1200×630), `icon-192.png` (первая иконка в `<head>` для выдачи Google, строго PNG
192×192), `favicon.ico`, `icon.svg`, `icon-512.png`, `apple-touch-icon.png`, `manifest.webmanifest`
— под свой бренд и цвета. Перечисли пользователю список бинарных файлов с размерами и дождись замены.

### A.6 Тексты и планы стартовых страниц → `strategy/site/<surface>/`

Планы `plans/<page>.yaml` и тексты `copy/<page>*.yaml` в шаблоне описывают сам шаблон. Подставь
снимок из `../strategy` (или перепиши файлы в `./strategy/` под проект, сохраняя схему; при наличии
соседа проверь `site_validate.py` и `copydeck.py check`). Разметка в `src/pages/_<page>/` строится
из блоков плана и строковых литералов не содержит.

### A.7 Редиректы → `content/redirects.yaml`

Удали демо-записи и внеси переезды старого сайта (`{ from, to, status }`, один хоп; `from` пишется
как был — с регистром, кириллицей, слешем и `?query`, rule `content-invariants`). Обнови связанные
тесты `src/app/middleware/index.server.test.ts` (под свои адреса) и
`src/app/middleware/redirects.test.ts` (пустая таблица с комментарием валидна).

### A.8 Env-контракт

Источник: `docs/stack/config.md`. Каждый новый runtime-ключ добавляется в три места:
`src/shared/config/runtime.ts`, `.env.example` и таблицу `docs/reference/deployment.md`. Публичные
идентификаторы сборки живут в `src/shared/config/site.ts`, а не в env. Собери список обязательных
ключей VPS (`SITE_URL`, канал формы, `ROBOTS_POLICY` для staging) для будущего handoff в хаб
`<org>/infra`.

### A.9 Прунинг reference-набора

По выбранному в пункте 5 режиму выполни `references/prune.md` — **после** того, как спроектированы
собственные страницы.

### A.10 Шаблонная мета

- `README.md` — переписать под конкретный сайт (назначение, запуск, команды, ссылки на `docs/`), без
  упоминаний «шаблон» и имени `seo-frontend-template`.
- `CONTRIBUTING.md` и `SECURITY.md` — адаптировать под команду и контакты проекта.
- `docs/getting-started.md` — удалить (`git rm docs/getting-started.md`) и убрать ссылку на него из
  `docs/README.md` и `CLAUDE.md`.
- `docs/reference/ecosystem.md` — заменить «этот шаблон» на «этот сайт», сохранив карту соседей,
  контракты и раздел «Обвязка — из шаблона».
- Одноразовые скиллы онбординга — удалить вместе с симлинками
  (`git rm -r .claude/skills/init-service .claude/skills/de-template .agents/skills/init-service .agents/skills/de-template`)
  и снять их строки из таблицы скиллов в `CLAUDE.md`. Рабочие скиллы (`smartdev`, `plan`,
  `stack-deep-dive`, `scaffold`, `content`, `seo-audit`, `release`, `upgrade`) и `.template/`
  обязательно сохраняются.
- `.claude/plans/` — удалить планы разработки самого шаблона, оставить чистый `backlog.md` проекта.
- `CLAUDE.md` — заменить шапку «шаблон» на описание сайта, сохранив правила, команды, инварианты и
  блок дотошности и гигиены.

## Этап B — сборка артефактов проекта

По снимку `./strategy/` (`site/<surface>/site-map.yaml`, `plans/<page>.yaml`) и `ready.yaml`
вызвать `/scaffold`:

- `collections[]` карты и `docs/stack/content.md` → `/scaffold collection`;
- недостающие блоки из секций `plans/<page>.yaml` → `/scaffold block`;
- страницы из `site-map.yaml` (у лендинга без карты — `plans/*.yaml`) → `/scaffold page`;
- сценарии и служебные маршруты из `docs/stack/{routing,rendering,api}.md` → `/scaffold feature` и
  `/scaffold route`.

После каждого шага — `pnpm typecheck && pnpm lint && pnpm steiger` зелёные.

## Финал

```bash
grep -n 'example: true' strategy/facts*.yaml && echo "STOP: остались демо-факты"
pnpm check
```

Зелёный `pnpm check` (включая `check:identity`, `check:prose` и живой `test:http`) подтверждает, что
в собственных файлах форка не осталось ни одной строки и ни одного файла лица шаблона. Онбординг
закрыт — дальше штатный цикл `/smartdev` → `/plan` → `/scaffold` → `/content` → `/release`.
