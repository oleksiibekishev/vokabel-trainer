# CLAUDE.md — Vokabeltrainer

## Що це
PWA-тренажер слів (списки англ./нім./укр.): чистий HTML/CSS/JS без сервера й без збірки, дані лише в localStorage (`vokabeltrainer.v1`). Деплой — GitHub Pages з `main`: https://oleksiibekishev.github.io/vokabel-trainer/

## Стек і версії
- Vanilla JS (ES-модулі), без `package.json` і залежностей; шрифти локально в `fonts/`.
- Тести: Node 22 (`node:test`) і Playwright + Chromium (у хмарній сесії вже встановлені, `require('playwright')` працює звідусіль — нічого не ставити).
- Локальний сервер: Python 3 `http.server`.

## Команди (перевірено)
- Запуск: `setsid nohup python3 -m http.server 8765 >/dev/null 2>&1 &` → http://localhost:8765/ (з простим `&` сервер гине між командами).
- Юніт-тести (~1 с): `node --test tests/core.test.mjs`
- E2E (~3 хв, потрібен сервер): `node tests/e2e.cjs http://localhost:8765/ [папка-для-скріншотів]` → `E2E OK`
- Typecheck: немає (не TS). Синтаксис: `for f in js/*.js; do node --input-type=module --check < "$f" || echo "FAIL $f"; done` (звичайний `node --check js/x.js` ESM-помилок НЕ бачить).
- Build: немає — що в репо, те й віддається.

## Структура
- `index.html`, `manifest.webmanifest`, `sw.js` (offline-кеш, список `FILES`), `icons/`, `fonts/`
- `js/core.js` — чиста логіка без DOM (парсер, перевірка відповідей, рівні, спецраунди, мови, артиклі)
- `js/game.js` — гра: рівні, Endlos, Fehlertraining, 4 міні-гри; `js/bomb.js` + `css/zeitbombe.css` — Zeitbombe
- `js/main.js` — екрани, навігація (history), панелі `SHEETS`, налаштування, форма списку
- `js/store.js` — увесь стан і localStorage; `js/i18n.js` — тексти `de` + `uk`
- `js/ui.js` — DOM-хелпери, іконки, діалоги, звуки; `js/streak.js` — серія днів і календар
- `js/artikel.js` / `js/intro.js` / `js/keyboard.js` — режим Artikel / інтро / власна клавіатура
- `js/builtin-lists.js` — вбудовані списки; `css/style.css` — увесь інший CSS
- `tests/core.test.mjs` — юніт-тести core; `tests/e2e.cjs` — один довгий Playwright-сценарій

## Правила коду
- DOM тільки через `h(tag, attrs, ...children)` з ui.js; іконки `icon(name)` (SVG-рядки в `ICONS`, ui.js); діалоги `modal({...})` → Promise, `confirmDialog`, `toast`; звук і вібрація `sfx.*`.
- Тексти тільки `t('key', {vars})` (+ `tDays`, `tList`); новий ключ — в обидва блоки, `de:` і `uk:`.
- Стан тільки через функції store.js (вони самі роблять `save()`); міграції старих даних — у `sanitize()`.
- Нова логіка без DOM — у core.js, з тестом у core.test.mjs.
- Сторони слова: `w.en` = ліва колонка, `w.de` = права; справжні мови — `listLangs(list)` / `game.lang`, «Englisch» не хардкодити.
- Режим гри має інтерфейс `start / destroy / holdFor / askQuit` (+ `ended`, `destroyed`), як `Game` і `ArticleGame`.
- Кольори — CSS-змінні в `:root` + `prefers-color-scheme: dark`; анімації через змінні `--a-*` з варіантом для `prefers-reduced-motion`.
- Тестові хуки: `window.__vtMods` (`'off'` або `{ 4: 'wirbel' }`), `window.__vtTiming`, `window.__vtGame`.
- Новий JS/CSS-файл → у `FILES` в sw.js. Кожен реліз: `VERSION` (sw.js) = `APP_VERSION` (js/main.js), підняти обидва.
- Коментарі в коді англійською; README і коміти німецькою; UI — de/uk.
- Коміти: автор як у `git log -1 --format='%an <%ae>'`; push у хмарі: `git -c push.negotiate=true push origin main` (теги проксі не пускає).

## Перевірка перед завершенням
1. Синтаксис модулів (команда вище). 2. `node --test tests/core.test.mjs`. 3. Сервер + `node tests/e2e.cjs http://localhost:8765/`.
4. Змінилась поведінка — оновити розділ README (нім.) і за потреби e2e. 5. Перед пушем — підняти `VERSION`/`APP_VERSION`.

## Великі файли (>30 КБ) — не читати цілком
`css/style.css` 102 КБ · `tests/e2e.cjs` 66 КБ · `js/game.js` 66 КБ · `js/main.js` 41 КБ · `js/i18n.js` 37 КБ · `js/core.js` 35 КБ.
- Шукати `grep -n`, читати діапазоном рядків (Read з offset/limit або `sed -n 'a,bp'`).
- Розділи: `grep -n "^/\* ---------- " css/style.css`; `grep -n "// ---------- " js/game.js js/main.js js/core.js tests/e2e.cjs` (у e2e — нумеровані сценарії `8j.` тощо).
- i18n: `grep -n "ключ:" js/i18n.js` дає дві знахідки (de і uk); початок блоків — `grep -n "^  uk: {" js/i18n.js`.
- `fonts/*.woff2`, `icons/*.png` — бінарні, не відкривати.

## Документи
- `README.md` (нім.): правила гри, формат списків, власна клавіатура, дизайн, «Für Entwickler». Спершу `grep -n "^#" README.md`, потім лише потрібний розділ.
- Дизайн-система (приватний артефакт): https://claude.ai/artifact/MjvyuunRVasrDhBpsse2wR — токени й компоненти; читати `project/README.md` або потрібний `components/<Name>/README.md`.
- Окремого плану чи специфікації в репо немає.
