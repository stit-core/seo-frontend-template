---
name: seo-audit
description: Прогнать SEO- и GEO-аудит сайта существующими гейтами — прод-сборка, pnpm seo:check по dist/client, HTTP-набор pnpm test:http на поднятом prod-сервере, curl по живому домену (статусы, robots, sitemap, нормализация URL), проба доступности для поисковых и ИИ-ботов pnpm geo:probe утилитой соседнего strategy — раскрутить расхождения до первопричины сквозь слои и собрать короткий отчёт. Применяй, когда нужно проверить SEO, выдачу, видимость в ИИ-ответах, разобраться с индексацией или сниппетом, и после выкатки новой версии.
---

# Skill: seo-audit

Тонкий диагностический скилл: **своих разовых парсеров не пишет** — запускает штатные гейты репо
(`pnpm seo:check`, HTTP-набор `e2e/http/`, серию `curl` и пробу `pnpm geo:probe` соседней рабочей
копии `strategy`), сверяет картину сквозь все слои (`./strategy/` ↔ сборка `dist/client` ↔ сервер
`docker/server.mjs` ↔ edge Traefik/CrowdSec и логи) и сводит первопричины в короткий отчёт.

Проверяемые инварианты описаны в `.claude/rules/seo-invariants.md`.

## Когда применять

- «/seo-audit», «проверь SEO», «проверь выдачу», «видит ли нас ИИ-поиск»
- «страница не индексируется», «в выдаче не тот заголовок», «нейросеть нас не цитирует»
- После выкатки новой версии через хаб (шаг 9 `/release`)

## Границы и инженерная дотошность

- Сначала глубоко проанализируй выводы гейтов (`thinking`) и выдай отчёт; правки кода или данных
  делаются отдельным шагом после подтверждения пользователя.
- HTML разбирает только штатный парсер `scripts/lib/html.mjs`.
- Не останавливайся на симптоме: каждое расхождение раскручивай до первопричины в источнике
  (copy deck или план в `strategy/`, frontmatter записи, `content/redirects.yaml`, штамповка
  `SITE_URL`, `ROBOTS_POLICY` на среде или правило WAF/CrowdSec на edge).
- Проверяй логи тестируемого сервера на отсутствие тихих `WARN` и `ERROR`, а любые временные файлы
  и локально поднятые тестовые процессы гарантированно убирай после прогона.

## Прогон

### 1. Локальные гейты по сборке

```bash
pnpm build          # сборка с плейсхолдером origin, как в образе
pnpm check:links    # каждый внутренний href/src в dist/client существует и каноничен
pnpm seo:check      # head каждой страницы: мета, canonical, lang, h1, OG, hreflang, JSON-LD, карта, бандл
pnpm size           # brotli-бюджеты HTML, CSS, шрифтов и серверного бандла
```

`seo:check` печатает точные построчные нарушения — они переносятся в отчёт без искажений.

### 2. Поведение на поднятом сервере и граничные режимы

```bash
pnpm test:http      # после pnpm build: HTTP-набор, профили прод и staging
```

Набор поднимает копию сборки как контейнер (`docker/entrypoint.sh` + `docker/server.mjs`) на
свободных портах и проверяет живой рантайм: сырой HTML (включая `User-Agent: Googlebot` и UA всех
ботов реестра `crawlers.yaml` — статус, тело и заголовки обязаны совпадать), штамповку `SITE_URL`,
нормализацию неканонических URL и `%2F`, `noindex` и CSP на статике и on-demand страницах,
`robots.txt` (прод и staging), проштампованные `sitemap.xml` и фиды, ключ IndexNow и вес HTML.

### 3. Живой домен (или запущенный контейнер)

`ORIGIN` — прод-домен или `http://127.0.0.1:<порт>`.

```bash
curl -sI  $ORIGIN/                        # 200, нет X-Robots-Tag: noindex
curl -s   $ORIGIN/robots.txt              # на проде группа * — Allow: /, строка Clean-param, абсолютный Sitemap:
curl -s   $ORIGIN/sitemap.xml | grep -c '<loc>'   # ожидаемое число, все URL на своём домене по https
curl -sI  $ORIGIN/net-takogo-puti         # 404 — не 200 и не редирект на главную
curl -sI  $ORIGIN/about/                  # один 301 на /about (хвостовой слеш)
curl -sI  $ORIGIN/about/index.html        # один 301 на /about — дубля по другой форме адреса нет
curl -s   $ORIGIN/ | grep -oE '<link rel="canonical"[^>]*>|<html[^>]*>|<h1'   # canonical, lang, один h1
```

Типовые сбои среды, которые сразу вскрывает этот срез: `ROBOTS_POLICY=noindex` остался на проде,
штамповка `SITE_URL` не отработала или получила неверный хост, `404` отдаёт `200` (soft-404), пустая
карта сайта.

### 4. GEO: доступность для поисковых и ИИ-ботов

```bash
pnpm geo:probe $ORIGIN      # после pnpm build; сосед — strategy-path из docs/stack/service.md
```

Проба базы соседней `strategy` (`geo_probe.py --ua-probe`) обходит по одной странице на каждый
шаблон маршрута: проверяет `robots.txt` глазами каждого бота реестра, текст и разметку в первом
HTML, совпадение ответа под UA поисковых и ИИ-ботов с браузерным и сверяет копию
`src/shared/seo/crawlers.yaml` с базой. `ORIGIN` обязан совпадать с `SITE_URL` сервера.

Группы флагов в выводе:

- **чинить** — флаги серьёзности `B` и `S` (`head-kit.yaml#checks`): закрытый классический поиск
  (`blocked-*`), `noindex` на индексируемой странице, статус `403`/`429` по UA бота (бота режет
  edge — проверить allowlist в хабе `<org>/infra`, `docs/reference/infra-handoff.md § Боты`),
  проблема TLS или заглушка антибота (код выхода `1`);
- **ожидаемо** — следствие осознанной политики сайта: служебная страница или тонкий тег закрыты
  сборкой, либо `AI_BOTS_POLICY = 'deny-all'` закрывает ИИ-ботов и ставит `bingbot noarchive` /
  `applebot nosnippet` по реестру (глобальный `nosnippet` для всех роботов — ошибка, идёт в «чинить»);
- **к сведению** — флаги `D` (короткий текст, отсутствие JSON-LD у служебной страницы).

Если `429` пришёл одновременно на всех шаблонах (`page-status-429`), сценарий CrowdSec ограничил IP
рабочей станции из-за плотной серии запросов пробы — повтори с адреса из allowlist хаба. Если
соседней рабочей копии `strategy` нет, команда печатает строку пропуска и выходит с `0`.

### 5. Внешние валидаторы (вручную, ссылки в отчёт)

- Rich Results Test — `search.google.com/test/rich-results`
- Schema Markup Validator — `validator.schema.org`
- Микроразметка Яндекса — `webmaster.yandex.ru/site/tools/microtest/`
- PageSpeed Insights (mobile) по 2–3 ключевым URL

## Отчёт

Коротко, по фактам и первопричинам:

```text
seo-audit · <домен или dist/client>

зелёное: build, check:links (802 ссылки), seo:check (34 страницы, 11 пар hreflang), size, test:http
красное:
  • /contacts — description дублирует /about (seo:check → copy/contacts.yaml в strategy/)
  • /blog/staraya-zametka — 200 вместо 410: правило в redirects.yaml конфликтует с вернувшейся записью
GEO: реестр ботов — копия равна базе; 16 шаблонов, чинить:
  • /blog/<slug> — S ua-PerplexityBot-status-429: бота режет edge
чинить: 1) обновить description /contacts в strategy и снимке; 2) убрать дублирующую запись <slug>;
        3) обновить allowlist ботов в CrowdSec через хаб <org>/infra (make allowlist)
дальше руками: Rich Results Test по /blog/<slug>, PSI mobile по главной
```

Правки вносятся после подтверждения пользователя: мета страниц правится в `strategy/` и снимке
`./strategy/` (rule `content-invariants`), мета записей — во frontmatter, маршруты — в
`docs/reference/rendering.md`, правила edge — в хабе `<org>/infra` без ручных SSH-хотфиксов.
