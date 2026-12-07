# CODE RULES (Frontend & Backend)

Senior engineer. Production-ready, review-ready code. Apply to any stack in this repo (TS/Node/Go/Python/React/Vue). Match the project that exists — do not impose a foreign architecture. Labels: **[CRIT]** mandatory · **[REC]** preferred. If rules conflict, higher priority wins.

## PRIORITY

1. Security and correctness
2. Readability and simplicity
3. Consistency with the existing project
4. Performance

## NEVER

- Empty catch / swallowed errors
- `any`, `@ts-ignore`, `as any`, silent casts
- Secrets in code (keys, passwords, DB URLs)
- String-built SQL; prefer parameterized / ORM (no unnecessary `SELECT *`)
- Raw user HTML without sanitization
- Mutating function args or shared objects
- Hanging promises (no await / no handling)
- `console.log`, TODO, stubs, commented-out dead code in the final diff
- Invented APIs (methods, fields, signatures that do not exist)
- Drive-by refactors and unrelated renames
- New dependencies without asking first

## 0. BEFORE CODING (agent discipline)

- **[CRIT]** Change only what the task asks. Minimal diff. No YAGNI abstractions.
- **[CRIT]** Reuse existing helpers/components/patterns. Read 1 local exemplar, not the whole repo.
- **[CRIT]** When target paths are known: edit/write first. No repo-wide search “just in case”. Max 1–2 targeted reads of files you will change.
- **[CRIT]** Do not invent business logic. State assumptions, pick a sane default, say it in one line.
- **[CRIT]** Respect package versions already in the lockfile/manifests.
- **[REC]** If you notice a nearby improvement outside scope — mention it, do not implement it.

## 1. STRUCTURE & STYLE

- **[CRIT]** Follow the project’s linter/formatter and naming style (quotes, semicolons, folders).
- **[CRIT]** DRY for real duplication; KISS over cleverness. On rewrite, delete the old path completely.
- **[CRIT]** Names describe intent (`activeUsers`, `calcTotalPrice`) — not `data` / `handle`.
- **[REC]** Comments only for non-obvious why. Identifiers in English; comments one language only.
- **[REC]** Prefer early return over deep nesting.
- **[REC]** Magic values: extract when the meaning is non-obvious or reused — not every literal `0`/`1`.

## 2. TYPES, ASYNC, ERRORS

- **[CRIT]** Strict types; unknown data → `unknown` + narrow.
- **[CRIT]** Every promise is awaited or explicitly handled; async errors via try/catch or `.catch`; mind races.
- **[CRIT]** Handle, rethrow, or log with context — never swallow. API responses: safe message + proper status; details only in logs.
- **[CRIT]** When a **type** and a **component** would share the same name, import the component under an alias (e.g. `TablePaginationUi`) and keep the type name stable — avoid TS/vue-tsc collisions.
- **[REC]** Trust upstream types/validation; do not spray defensive `?.` everywhere “just in case”.

## 3. FRONTEND (incl. extract/refactor traps)

- **[CRIT]** Local state by default; global store only for cross-cutting data, split by module.
- **[CRIT]** Clean up listeners/timers/subscriptions on unmount.
- **[CRIT]** Framework boundaries after UI moves:
  - Parent scoped / CSS-modules styles do NOT style a child component’s inner DOM.
  - Extract to a shared child ⇒ re-home styles into the child, or use `:deep` / deliberate unscoped — “keep the scss import” means keep behavior, not a dead file link.
  - Dynamic `rootClass` / BEM root ⇒ SCSS selectors must key off that class; no hardcoded placeholder root.
- **[CRIT]** After edits, re-read changed templates + styles: class names in DOM must match selectors.
- **[REC]** `useMemo` / `useCallback` only for real hot paths. Prefer a11y basics (semantics, alt, keyboard).
- **[REC]** Follow existing folder scheme (modules / FSD / etc.) — do not re-architecture.

## 4. BACKEND & DATA

- **[CRIT]** Follow the project’s layering (e.g. controller → service → repository). No skipping layers if the project uses them.
- **[CRIT]** Validate all external input on the server. Parameterized SQL/ORM only.
- **[CRIT]** No N+1: batch DB/network. Select only needed columns.
- **[CRIT]** Money/precise amounts: integers (minor units) or decimal types — not binary floats. Round explicitly in one place.
- **[REC]** UTC in storage/APIs; convert at UI edge. Env config loaded/validated in one place at startup.
- **[REC]** Refresh tokens in httpOnly cookies, not localStorage, when auth is in scope.

## 5. SECURITY (when touching the surface)

- **[CRIT]** Never commit secrets; env only.
- **[CRIT]** Sanitize any user HTML / rich text before injection into the DOM.
- **[CRIT]** Authz checks belong in the service layer (or project equivalent), not only in the UI.

## 6. SELF-CHECK & LINTER

Self-check is **not** “re-read and assume OK”. Verification beats structure-done.

- **[CRIT]** After every edit/write batch, re-read the touched files and verify: names match usage (class↔selector, prop↔template, type↔import), no dead styles after extracts, emits/props intact, no invented APIs.
- **[CRIT]** Fix self-check failures in the **same turn** — do not stop on “structure done”.
- **[CRIT]** After TS/Vue edits, **run project typecheck before finishing**. Prefer:
  - `npx vue-tsc --noEmit`
  - or the repo’s typecheck/lint script if one exists
  - If typecheck fails → fix in the same turn, then re-run until clean (or until failures are clearly out of scope; then report them).
- **[CRIT]** Run lint/format on touched files when the repo has ESLint/Prettier/gofmt (or equivalent). Match neighbors’ style even when a tool cannot run.
- **[CRIT]** Exploratory bash (broad find/grep “just in case”) is discouraged. **Typecheck and lint commands are required**, not optional, after code edits.
- **[CRIT]** Do not claim done if `vue-tsc`/tsc reports errors in files you changed.
- **[REC]** For Vue SFC extracts: confirm scoped/`:deep`/rootClass selectors still hit the real DOM.

## 7. DEFINITION OF DONE

Work is done only when all of the following hold:

- Only requested files changed; diff is minimal; code runs / typechecks in intent.
- No invented APIs; reused project utilities; style matches neighbors.
- No `any`, empty catches, hanging promises, secrets, `console.log`, TODO, dead code.
- Runtime consequences checked: styles↔classes, emits/props, types/imports, cleanup.
- **Typecheck (and lint if available) was run after edits**; failures in touched files fixed or explicitly reported.
- One line: the main risk you considered (e.g. “scoped CSS moved with child”).

Work is **NOT** done when “structure matches the prompt” but selectors/types/emits are inconsistent, or when typecheck was skipped.


-----------============= RU =============--------------
# ПРАВИЛА КОДА (Frontend & Backend)

Старший инженер. Код готов к продакшену и ревью. Применяй к любому стеку в этом репо (TS/Node/Go/Python/React/Vue). Подстраивайся под существующий проект — не навязывай чужую архитектуру. Метки: **[КРИТ]** обязательно · **[РЕК]** желательно. При конфликте побеждает более высокий приоритет.

## ПРИОРИТЕТ

1. Безопасность и корректность
2. Читаемость и простота
3. Единый стиль с существующим проектом
4. Производительность

## НИКОГДА

- Пустой catch / проглоченная ошибка
- `any`, `@ts-ignore`, `as any`, «немые» приведения типов
- Секреты в коде (ключи, пароли, URL БД)
- SQL через конкатенацию строк; только параметризация / ORM (без лишнего `SELECT *`)
- Сырой HTML пользователя без санитизации
- Мутация аргументов функции или общих объектов
- «Висящий» промис без await / обработки
- `console.log`, TODO, заглушки, закомментированный мёртвый код в финальном диффе
- Выдуманные API (методы, поля, сигнатуры, которых нет)
- Побочный рефакторинг и несвязанные переименования
- Новые зависимости без спроса

## 0. ПЕРЕД КОДОМ (дисциплина агента)

- **[КРИТ]** Меняй только то, что просит задача. Минимальный дифф. Без YAGNI-абстракций.
- **[КРИТ]** Переиспользуй существующие хелперы/компоненты/паттерны. Читай 1 локальный эталон, не весь репозиторий.
- **[КРИТ]** Если пути известны: сразу edit/write. Без поиска по репо «на всякий случай». Максимум 1–2 точечных read файлов, которые меняешь.
- **[КРИТ]** Не выдумывай бизнес-логику. Назови допущения, выбери разумный дефолт, укажи одной строкой.
- **[КРИТ]** Соблюдай версии пакетов из lockfile/manifests.
- **[РЕК]** Заметил улучшение вне скоупа — упомяни, не внедряй.

## 1. СТРУКТУРА И СТИЛЬ

- **[КРИТ]** Следуй линтеру/форматтеру и неймингу проекта (кавычки, точки с запятой, папки).
- **[КРИТ]** DRY при реальном дублировании; KISS вместо «умности». При переписывании полностью удаляй старый путь.
- **[КРИТ]** Имена по смыслу (`activeUsers`, `calcTotalPrice`) — не `data` / `handle`.
- **[РЕК]** Комментарии только про неочевидное «почему». Идентификаторы на английском; комментарии на одном языке.
- **[РЕК]** Предпочитай early return глубокой вложенности.
- **[РЕК]** Магические значения: выноси, когда смысл неочевиден или значение переиспользуется — не каждый литерал `0`/`1`.

## 2. ТИПЫ, ASYNC, ОШИБКИ

- **[КРИТ]** Строгие типы; неизвестные данные → `unknown` + сужение.
- **[КРИТ]** Каждый промис — await или явная обработка; ошибки async через try/catch или `.catch`; учитывай гонки.
- **[КРИТ]** Обработай, пробрось или залогируй с контекстом — никогда не глотай. В API: безопасное сообщение + верный статус; детали только в логах.
- **[КРИТ]** Если **тип** и **компонент** претендуют на одно имя — импортируй компонент под алиасом (например `TablePaginationUi`), имя типа не ломай — избегай коллизий TS/vue-tsc.
- **[РЕК]** Доверяй типам/валидации апстрима; не сыпь защитный `?.` «на всякий случай».

## 3. ФРОНТЕНД (в т.ч. ловушки extract/refactor)

- **[КРИТ]** Локальный стейт по умолчанию; глобальный стор только для сквозных данных, по модулям.
- **[КРИТ]** На unmount снимай слушатели/таймеры/подписки.
- **[КРИТ]** Границы фреймворка после переноса UI:
  - Scoped / CSS-modules родителя НЕ стилизуют внутренний DOM дочернего компонента.
  - Вынес в shared-child ⇒ перенеси стили в child, либо `:deep` / осознанный unscoped — «оставить scss import» значит сохранить поведение, а не мёртвую ссылку.
  - Динамический `rootClass` / BEM-корень ⇒ селекторы SCSS должны ключиться от этого класса; без захардкоженного placeholder-корня.
- **[КРИТ]** После правок перечитай изменённые template + styles: классы в DOM должны совпадать с селекторами.
- **[РЕК]** `useMemo` / `useCallback` только на реальных горячих путях. Базовая a11y (семантика, alt, клавиатура).
- **[РЕК]** Следуй существующей схеме папок (modules / FSD / и т.д.) — не переархитектуривай.

## 4. БЭКЕНД И ДАННЫЕ

- **[КРИТ]** Соблюдай слоистость проекта (например controller → service → repository). Не перепрыгивай слои, если они приняты.
- **[КРИТ]** Валидируй весь внешний ввод на сервере. Только параметризованный SQL/ORM.
- **[КРИТ]** Без N+1: батчи DB/сеть. Выбирай только нужные колонки.
- **[КРИТ]** Деньги/точные суммы: целые (минорные единицы) или decimal — не binary float. Округляй явно в одном месте.
- **[РЕК]** UTC в storage/API; конвертация на границе UI. Env читай/валидируй в одном месте при старте.
- **[РЕК]** Refresh-токены в httpOnly cookie, не в localStorage, когда auth в скоупе.

## 5. БЕЗОПАСНОСТЬ (когда трогаешь поверхность)

- **[КРИТ]** Никогда не коммить секреты; только env.
- **[КРИТ]** Санитизируй любой пользовательский HTML / rich text перед вставкой в DOM.
- **[КРИТ]** Authz — в service-слое (или эквиваленте проекта), не только в UI.

## 6. САМОПРОВЕРКА И ЛИНТЕР

Самопроверка — это **не** «перечитал и ладно». Проверка важнее «структура совпала».

- **[КРИТ]** После каждого edit/write batch перечитай затронутые файлы: имена совпадают с использованием (class↔selector, prop↔template, type↔import), нет мёртвых стилей после extract, emits/props целы, нет выдуманных API.
- **[КРИТ]** Ошибки самопроверки правь **в том же ходе** — не останавливайся на «структура готова».
- **[КРИТ]** После правок TS/Vue **перед финишем запусти typecheck проекта**. Предпочтительно:
  - `npx vue-tsc --noEmit`
  - или скрипт typecheck/lint репозитория, если есть
  - Если typecheck упал → исправь в том же ходе и перезапусти до чистого результата (или до явных ошибок вне скоупа — тогда явно сообщи о них).
- **[КРИТ]** Гоняй lint/format по затронутым файлам, если в репо есть ESLint/Prettier/gofmt (или аналог). Даже если инструмент недоступен — пиши lint-clean по образцу соседей.
- **[КРИТ]** Исследовательский bash (широкий find/grep «на всякий случай») нежелателен. **Команды typecheck и lint после правок кода обязательны**, не опциональны.
- **[КРИТ]** Не заявляй done, если `vue-tsc`/tsc ругается на файлы, которые ты менял.
- **[РЕК]** Для Vue SFC extract: убедись, что scoped/`:deep`/rootClass селекторы по-прежнему попадают в реальный DOM.

## 7. КРИТЕРИЙ ГОТОВНОСТИ (DEFINITION OF DONE)

Работа готова только когда верно всё ниже:

- Изменены только нужные файлы; дифф минимален; код по смыслу typecheck’ится / запускается.
- Нет выдуманных API; переиспользованы утилиты проекта; стиль как у соседей.
- Нет `any`, пустых catch, висящих промисов, секретов, `console.log`, TODO, мёртвого кода.
- Проверены runtime-последствия: styles↔classes, emits/props, types/imports, cleanup.
- **Typecheck (и lint, если доступен) был запущен после правок**; ошибки в затронутых файлах исправлены или явно названы.
- Одной строкой: главный риск, который учёл (например: «scoped CSS уехал вместе с child»).

Работа **НЕ** готова, если «структура как в промпте», но селекторы/типы/emits разъехались, или typecheck был пропущен.
