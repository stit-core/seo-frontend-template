# Профиль репо для /plan — seo-frontend-template

- **Роль:** сервис — Astro SEO-сайт (`<org>/site`). Работа приходит из корня проекта — задачей или
  фазой программы хаба `<org>/infra` (`parent: infra:<slug>`) — или прямым заходом. Итог — образ в
  реестре (`/release`); выкатка тега через хаб — только там (`make bump SVC=site`).
- **Маршрут задачи:** описан в `CLAUDE.md § Точка входа` — содержательные изменения ведутся через
  план в `.claude/plans/<slug>.md` (подкаталоги и расширения кроме `.md` запрещены валидатором);
  атомарные правки и багфиксы идут напрямую.
- **Гейт перед «готово»:** `pnpm check` (состав — rule `tests-pipeline` § Gate).
- **Проверка планов:** `pnpm plan:check` (входит в `pnpm check` и `pre-commit` при правке
  `.claude/plans/`).
- **Сводка планов:** `pnpm plan:check --summary`.
- **Коммит плана:** `meta(plan): …`.
- **Типовые проверки шагов:** `pnpm vitest run <путь>` → passed · `pnpm check:content` → OK ·
  `pnpm build` → собрано · `pnpm check:links` → без битых ссылок · `pnpm seo:check` → OK ·
  `pnpm size` → в бюджетах · `pnpm test:http` → passed (живой HTTP-рантайм со штамповкой
  `SITE_URL`) · `pnpm test:e2e` → passed (браузерный набор) · `pnpm check` → зелёный.
- **Показ результата:** страница в браузере — `pnpm dev`, порт 4321 (остановка демона:
  `pnpm astro dev stop`); кадры шаблонов страниц — `test-results/frames/` после `pnpm test:e2e`.
- **Handoff:** в хаб `<org>/infra` — новый образ, runtime-env, ресурсные лимиты (`mem_limit`) и
  требования к edge сервиса `site` (блок `=== INFRA HANDOFF ===` из `/release`, контракт —
  `docs/reference/infra-handoff.md`, отдельного файла-накопителя нет); в `<org>/strategy` —
  расхождения со слоем страницы `site/<surface>/` и пакетом дизайна `design/` (правятся там её
  скиллами).
- **Разбор падений:** отдельного скилла нет — раскручивай первопричину сквозь слои (`./strategy/` ↔
  сборка `dist/` ↔ заголовки/CSP/JSON-LD ↔ `docker/server.mjs` и JSON-лог), сначала воспроизводящий
  тест, затем фикс.
- **До плана выясни:**
  - какая единица слоя страницы (`<org>/strategy`, `docs/projects/<slug>/site/<surface>/`:
    `site-map.yaml`, `plans/<page>.yaml`, `copy/<page>*.yaml` и `design/<surface>/ready.yaml`)
    описывает задачу; если её нет — это работа `strategy` (`/design-deep-dive`), а не этого репо;
  - где исполняется код: сборка, запрос или остров (`render-safety`) — и не попадает ли секрет в
    клиент или HTML;
  - контент: коллекция, схема, переводы и редиректы (`content-invariants`, `/content`);
  - SEO и GEO: canonical, hreflang, JSON-LD по `head-kit`, `robots.txt` и `sitemap.xml`
    (`seo-invariants`);
  - формы: без JS, антиспам-лестница, согласие на обработку ПДн без PII в логах (`forms-antispam`);
  - env (`SITE_URL`, runtime-ключи), бюджеты `size-limit` / `ISLANDS` и `mem_limit` контейнера,
    новая зависимость — запись в `docs/stack/dependencies.md`;
  - что из старого кода, стилей, блоков или конфигов удаляется тем же коммитом и какие граничные
    режимы HTTP-рантайма и чистоты логов проверяются на приёмке.
