---
name: upgrade
description: Обновить обвязку сайта из канонического шаблона seo-frontend-template — правила, скиллы, скрипты гейта, конфиги сборки и линтеров, e2e, docker, базовые слои src/app, src/shared, src/widgets и src/features по списку .template/paths (плюс правки кода форка по запросу PATHS из разделов «Безопасность» и «Платформа») до тега шаблона vX.Y.Z через pnpm template:update. Применяй, когда просят подтянуть обновления шаблона, когда pnpm template:update (--status или --remote) или /smartdev показывает тег шаблона новее .template/version, или у старого форка ещё нет .template/version.
---

# Skill: upgrade

Подтягивает улучшения из канонического шаблона `seo-frontend-template` в развёрнутый форк через
трёхстороннее слияние git (`pnpm template:update`, `scripts/template-update.sh`):

- **Обвязка шаблона** (`.template/paths`) — `CLAUDE.md`, `AGENTS.md`, `.claude/hooks`, `.claude/rules`,
  `.claude/settings.json`, рабочие скиллы `.claude/skills/*` и `.agents/{rules,skills}/*` (без
  одноразовых скиллов онбординга `init-service` и `de-template`, `plans/` и `stack-deep-dive/state/`),
  `scripts`, `.gate-fixtures`, `e2e`, `docker`, конфиги Astro/линтеров/Vitest, стационарные доки
  шаблона (без `docs/getting-started.md`), базовые слои `src/app` (без `tokens.css` и `fonts.ts`),
  `src/shared` (без `config/site.ts`), `src/widgets`, `src/features/{lead-form,preferences}`,
  служебные маршруты и общие тесты `src/pages/_tests/*`.
- **Код и данные форка** (вне `.template/paths`) — снимок `./strategy/`, записи `src/entities/*`,
  маршруты и композиции страниц форка, `content/redirects.yaml`, `public/`, `README.md`, `tokens.css`,
  `fonts.ts`, `site.ts`, `pnpm-lock.yaml`. Важные правки шаблона в этих путях выносятся в разделы
  `Безопасность:` и `Платформа:` аннотации тега: форк забирает их тем же переносом через
  `PATHS='<пути>'` или осознанно отклоняет (`PATHS=-`) с причиной в теле коммита.

Теги шаблона `vX.Y.Z` хранятся в форке в отдельном пространстве `refs/template/*`, чтобы не
пересекаться с релизами самого сайта (`refs/tags/v*`).

## Когда применять

- Задача пользователя или программа хаба `<org>/infra`: «подтяни обвязку шаблона до `vX.Y.Z`».
- `/smartdev`, `pnpm template:update --status` или `pnpm template:update --remote` сообщает:
  `в шаблоне новее: vX.Y.Z → pnpm template:update` — предложи перенос пользователю.
- У старого форка ещё нет `.template/version` — см. «Первый перенос у форка без версии».

Перенос затрагивает `docker/*`, `package.json`, `scripts/` и `.claude/` — запускай только по задаче
или с явного подтверждения пользователя (`CLAUDE.md § Границы`).

## Когда НЕ применять

- На каноническом репозитории шаблона (`origin` — `stit-core/seo-frontend-template`,
  `pnpm template:update --status` печатает `канон шаблона`): шаблон сам является источником обвязки.

## Процедура обновления

### 0. Проверить remote `template`

Remote шаблона обязан быть подключён с `--no-tags` и закрытым push (чтобы случайный push проекта не
ушёл в шаблон и публичное зеркало):

```bash
git remote get-url template >/dev/null 2>&1 ||
  git remote add --no-tags template git@git.stit.tech:stit-core/seo-frontend-template.git
git remote set-url --push template no_push
```

### 1. Просмотреть доступные теги и аннотации

```bash
pnpm template:update
```

Команда подтянет теги шаблона в `refs/template/v*`, покажет текущую версию `.template/version`, базу
переноса и аннотации всех новых тегов без изменения рабочего дерева. Формат разделов аннотации —
`docs/contributing.md § Версия обвязки`.

### 2. Решить пункты `Безопасность` и `Платформа` до переноса

Изучи разделы `Безопасность:` и `Платформа:` всех тегов интервала до целевого `TO`: после сдвига
`.template/version` на `TO` движок этот интервал повторно не предложит.

- Нужные пути форка передай в `PATHS='<пути из аннотаций>'` (файл, каталог или `:(exclude)<путь>`).
- Если ни один пункт кода форка не нужен — передай `PATHS=-`.
- Без `PATHS` при наличии пунктов `Безопасность` / `Платформа` скрипт откажет и выведет их список.
  Фиксы `Безопасность` отклоняются только с веской причиной.

### 3. Выполнить перенос

На чистом рабочем дереве:

```bash
pnpm template:update TO=vX.Y.Z PATHS='<пути или ->'
```

Первый перенос форка идёт от коммита шаблона, из которого создан форк (по дереву первого коммита),
последующие — от `.template/version`. Изменения ложатся в индекс (`git diff --cached`), версия в
`.template/version` обновляется:

- **Конфликты (`UU`, `AA` в `git status`)** — шаблон и форк правили одно место: аккуратно сведи обе
  правки по смыслу и выполни `git add` (забытый маркер конфликта завалит `pnpm check:prose`).
- **«нет в форке — не тронуты»** — файл, который форк удалил при прунинге (например, блог или блок),
  а шаблон обновил. Если файл форку не нужен — ничего делать не надо; если нужен — возьми из
  `git show refs/template/vX.Y.Z:<путь>`.
- **«шаблон удалил, форк менял»** — удали через `git rm` или оставь как собственный файл форка.

### 4. Пройти шаги аннотаций (`Breaking`, `Гейт`, `Эталон`)

- Выполни ручные миграции из `Breaking:` и адаптируй код форка под новые проверки из `Гейт:`.
- Раздел `Эталон:` описывает изменения демо-страниц и reference-контента шаблона — развёрнутому
  форку переносить их обычно не нужно.
- Проверь изменения в `.env.example` и `docs/reference/infra-handoff.md`: новые обязательные env,
  `mem_limit` или требования к Traefik/CrowdSec зафиксируй для следующего релиза сайта (`/release`).

### 5. Обновить lockfile, проверить живой рантайм и прогнать гейт

`pnpm-lock.yaml` не входит в `.template/paths`:

```bash
pnpm install
pnpm check
```

Убедись, что весь `pnpm check` (включая `check:prose`, `check:identity`, `seo:check` и живой
`test:http`) проходит чисто без тихих `WARN` и `ERROR`. Если обновление зависимостей или кода
сдвинуло фактическое покрытие тестов, актуализируй пороги в `vitest.config.ts` по правилу храповика
(rule `tests-pipeline`).

### 6. Закоммитить перенос

Коммит `chore(template): обвязка vX.Y.Z`. В теле коммита перечисли ручные правки и решение по
каждому пункту `Безопасность` и `Платформа` интервала:
- `перенесено: <пункт> (PATHS)`
- `отклонено: <пункт> — <причина>`

---

### Отмена переноса

Прервать незакоммиченный перенос — `git restore --source=HEAD --staged --worktree -- .` (`reset --hard`
и `clean -f` заблокированы в `permissions.deny`). Закоммиченный перенос откатывается через
`git revert`.

## Первый перенос у форка без версии

Если старый форк создан до появления `.template/version` и `scripts/template-update.sh`, запусти
движок напрямую из целевого тега шаблона (он сам найдёт базу по дереву первого коммита форка и
принесёт `.template/`):

```bash
git remote get-url template >/dev/null 2>&1 ||
  git remote add --no-tags template git@git.stit.tech:stit-core/seo-frontend-template.git
git remote set-url --push template no_push
git fetch --no-tags template 'refs/tags/v*:refs/template/v*'
bash <(git show refs/template/vX.Y.Z:scripts/template-update.sh) TO=vX.Y.Z PATHS='<пути или ->'
```

Если форк правили ещё до первого коммита («базы нет»), укажи базу явно по дате первого коммита
форка: `FROM=$(git rev-list -1 --before="$(git log --reverse --format=%cI | head -1)" template/main)`
(после `git fetch --no-tags template main:refs/remotes/template/main`). Далее — шаги 4–6.

## Anti-patterns

- ❌ `git fetch template --tags` или remote без `--no-tags` — теги шаблона смешаются с релизами сайта
- ❌ Ручное копирование файлов шаблона поверх форка — локальные правки пропадут без слияния
- ❌ `git add` файлов с неразрешёнными маркерами конфликта `<<<<<<<` / `>>>>>>>`
- ❌ Оставлять пункты `Безопасность` и `Платформа` без записи «перенесено / отклонено» в коммите
