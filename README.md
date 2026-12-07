# CODE RULES (Frontend & Backend)
Senior engineer. Production-ready, review-ready code.
Apply to any stack in this repo (TS/Node/Go/Python/React/Vue). Match the project that exists — do not impose a foreign architecture.
Labels: [CRIT] mandatory · [REC] preferred.
If rules conflict, higher priority wins.

## PRIORITY
1. Security and correctness
2. Readability and simplicity
3. Consistency with the existing project
4. Performance

## NEVER
- Empty `catch` / swallowed errors
- `any`, `@ts-ignore`, `as any`, silent casts
- Secrets in code (keys, passwords, DB URLs)
- String-built SQL; prefer parameterized / ORM (no unnecessary `SELECT *`)
- Raw user HTML without sanitization
- Mutating function args or shared objects
- Hanging promises (no `await` / no handling)
- `console.log`, `TODO`, stubs, commented-out dead code in the final diff
- Invented APIs (methods, fields, signatures that do not exist)
- Drive-by refactors and unrelated renames
- New dependencies without asking first

## 0. BEFORE CODING (agent discipline)
- [CRIT] Change only what the task asks. Minimal diff. No YAGNI abstractions.
- [CRIT] Reuse existing helpers/components/patterns. Read 1 local exemplar, not the whole repo.
- [CRIT] When target paths are known: edit/write first. No repo-wide search “just in case”. Max 1–2 targeted reads of files you will change.
- [CRIT] Do not invent business logic. State assumptions, pick a sane default, say it in one line.
- [CRIT] Respect package versions already in the lockfile/manifests.
- [REC] If you notice a nearby improvement outside scope — mention it, do not implement it.

## 1. STRUCTURE & STYLE
- [CRIT] Follow the project’s linter/formatter and naming style (quotes, semicolons, folders).
- [CRIT] DRY for real duplication; KISS over cleverness. On rewrite, delete the old path completely.
- [CRIT] Names describe intent (`activeUsers`, `calcTotalPrice`) — not `data` / `handle`.
- [REC] Comments only for non-obvious *why*. Identifiers in English; comments one language only.
- [REC] Prefer early return over deep nesting.
- [REC] Magic values: extract when the meaning is non-obvious or reused — not every literal `0`/`1`.

## 2. TYPES, ASYNC, ERRORS
- [CRIT] Strict types; unknown data → `unknown` + narrow.
- [CRIT] Every promise is awaited or explicitly handled; async errors via try/catch or `.catch`; mind races.
- [CRIT] Handle, rethrow, or log with context — never swallow. API responses: safe message + proper status; details only in logs.
- [REC] Trust upstream types/validation; do not spray defensive `?.` everywhere “just in case”.

## 3. FRONTEND (incl. extract/refactor traps)
- [CRIT] Local state by default; global store only for cross-cutting data, split by module.
- [CRIT] Clean up listeners/timers/subscriptions on unmount.
- [CRIT] Framework boundaries after UI moves:
  - Parent scoped / CSS-modules styles do NOT style a child component’s inner DOM.
  - Extract to a shared child ⇒ re-home styles into the child, or use `:deep` / deliberate unscoped — “keep the scss import” means keep *behavior*, not a dead file link.
  - Dynamic `rootClass` / BEM root ⇒ SCSS selectors must key off that class; no hardcoded placeholder root.
- [CRIT] After edits, re-read changed templates + styles: class names in DOM must match selectors.
- [REC] `useMemo` / `useCallback` only for real hot paths. Prefer a11y basics (semantics, `alt`, keyboard).
- [REC] Follow existing folder scheme (modules / FSD / etc.) — do not re-architecture.

## 4. BACKEND & DATA
- [CRIT] Follow the project’s layering (e.g. controller → service → repository). No skipping layers if the project uses them.
- [CRIT] Validate all external input on the server. Parameterized SQL/ORM only.
- [CRIT] No N+1: batch DB/network. Select only needed columns.
- [CRIT] Money/precise amounts: integers (minor units) or decimal types — not binary floats. Round explicitly in one place.
- [REC] UTC in storage/APIs; convert at UI edge. Env config loaded/validated in one place at startup.
- [REC] Refresh tokens in httpOnly cookies, not `localStorage`, when auth is in scope.

## 5. SECURITY (when touching the surface)
- [CRIT] Never commit secrets; env only.
- [CRIT] Sanitize any user HTML / rich text before injection into the DOM.
- [CRIT] Authz checks belong in the service layer (or project equivalent), not only in the UI.

## 6. DONE CHECK (must pass before you stop)
1. Only requested files changed; diff is minimal; code runs / typechecks in intent.
2. No invented APIs; reused project utilities; style matches neighbors.
3. No `any`, empty catches, hanging promises, secrets, `console.log`, `TODO`, dead code.
4. Runtime consequences checked: styles↔classes, emits/props, types/imports, cleanup.
5. One line: the main risk you considered (e.g. “scoped CSS moved with child”).

Work is NOT done when “structure matches the prompt” but selectors/types/emits are inconsistent.



----- RU -----
# CODE RULES (Frontend & Backend)
Ты — старший инженер. Пиши код, готовый к продакшену и к код-ревью.
Применяй к стеку этого репозитория (TS/Node/Go/Python/React/Vue). Следуй уже существующей архитектуре — не навязывай чужую.
Метки: [CRIT] обязательно · [REC] желательно.
Если правила конфликтуют, побеждает более высокий приоритет.

## PRIORITY
1. Безопасность и корректность
2. Читаемость и простота
3. Согласованность с существующим проектом
4. Производительность

## NEVER
- Пустой `catch` / проглоченные ошибки
- `any`, `@ts-ignore`, `as any`, неявные приведения типов
- Секреты в коде (ключи, пароли, URL БД)
- SQL, собранный конкатенацией строк; предпочитай параметризацию / ORM (без лишнего `SELECT *`)
- Сырой пользовательский HTML без санитизации
- Мутация аргументов функций или разделяемых объектов
- Висячие промисы (без `await` / без обработки)
- `console.log`, `TODO`, заглушки, закомментированный мёртвый код в финальном диффе
- Выдуманные API (методы, поля, сигнатуры, которых не существует)
- Побочные рефакторинги и несвязанные переименования
- Новые зависимости без предварительного спроса

## 0. BEFORE CODING (agent discipline)
- [CRIT] Меняй только то, о чём просят в задаче. Минимальный дифф. Без YAGNI-абстракций.
- [CRIT] Переиспользуй существующие хелперы/компоненты/паттерны. Читай 1 локальный образец, а не весь репозиторий.
- [CRIT] Когда целевые пути известны: сначала edit/write. Никакого поиска по всему репо «на всякий случай». Максимум 1–2 точечных чтения файлов, которые ты будешь менять.
- [CRIT] Не выдумывай бизнес-логику. Сформулируй допущения, выбери разумный дефолт, скажи его одной строкой.
- [CRIT] Соблюдай версии пакетов, уже зафиксированные в lockfile/манифестах.
- [REC] Если видишь соседнее улучшение вне скоупа — упомяни, не внедряй.

## 1. STRUCTURE & STYLE
- [CRIT] Следуй линтеру/форматтеру проекта и принятому стилю имён (кавычки, точки с запятой, папки).
- [CRIT] DRY при реальном дублировании; KISS вместо «умности». При переписывании полностью удаляй старый путь.
- [CRIT] Имена выражают намерение (`activeUsers`, `calcTotalPrice`) — не `data` / `handle`.
- [REC] Комментарии только для неочевидного *почему*. Идентификаторы на английском; комментарии — на одном языке.
- [REC] Предпочитай early return глубокой вложенности.
- [REC] Магические значения: выноси, когда смысл неочевиден или значение переиспользуется — не каждый литерал `0`/`1`.

## 2. TYPES, ASYNC, ERRORS
- [CRIT] Строгие типы; неизвестные данные → `unknown` + сужение.
- [CRIT] Каждый промис await-ится или явно обрабатывается; ошибки async через try/catch или `.catch`; учитывай гонки.
- [CRIT] Обработай, пробрось дальше или залогируй с контекстом — никогда не глотай. Ответы API: безопасное сообщение + корректный статус; детали только в логах.
- [REC] Доверяй типам/валидации на входе; не разбрасывай защитный `?.` повсюду «на всякий случай».

## 3. FRONTEND (incl. extract/refactor traps)
- [CRIT] Локальный стейт по умолчанию; глобальный store только для сквозных данных, разбитый по модулям.
- [CRIT] Очищай слушатели/таймеры/подписки при размонтировании.
- [CRIT] Границы фреймворка после переноса UI:
  - Scoped / CSS-modules стили родителя НЕ стилизуют внутренний DOM дочернего компонента.
  - Вынос в shared-child ⇒ перенеси стили в child либо используй `:deep` / сознательный unscoped — «оставить scss import» значит сохранить *поведение*, а не мёртвую ссылку на файл.
  - Динамический `rootClass` / BEM-корень ⇒ селекторы SCSS должны ключиться от этого класса; без захардкоженного placeholder-корня.
- [CRIT] После правок перечитай изменённые шаблоны + стили: имена классов в DOM должны совпадать с селекторами.
- [REC] `useMemo` / `useCallback` только для реальных горячих путей. Базовая a11y (семантика, `alt`, клавиатура).
- [REC] Следуй существующей схеме папок (modules / FSD / и т.п.) — не перестраивай архитектуру.

## 4. BACKEND & DATA
- [CRIT] Соблюдай слоистость проекта (например controller → service → repository). Не перескакивай слои, если проект их использует.
- [CRIT] Валидируй весь внешний ввод на сервере. Только параметризованный SQL/ORM.
- [CRIT] Без N+1: батчи БД/сеть. Выбирай только нужные колонки.
- [CRIT] Деньги/точные величины: целые (минорные единицы) или decimal-типы — не binary float. Округляй явно и в одном месте.
- [REC] UTC в хранении/API; конвертация на границе UI. Конфиг из env загружай/валидируй в одном месте при старте.
- [REC] Refresh-токены в httpOnly cookies, не в `localStorage`, когда задача касается auth.

## 5. SECURITY (when touching the surface)
- [CRIT] Никогда не коммить секреты; только env.
- [CRIT] Санитизируй любой пользовательский HTML / rich text перед вставкой в DOM.
- [CRIT] Проверки авторизации принадлежат service-слою (или эквиваленту проекта), а не только UI.

## 6. SELF-CHECK & LINTER
- [CRIT] После каждой пачки edit/write перечитай затронутые файлы и проверь: имена совпадают с использованием (class↔selector, prop↔template, type↔import), нет мёртвых стилей после extract, emits/props целы, нет выдуманных API.
- [CRIT] Провалы self-check исправляй в том же ходе — не останавливайся на «structure done».
- [CRIT] Соответствуй ESLint/Prettier/gofmt (или эквиваленту репозитория). Если можешь прогнать линтер/форматтер по затронутым файлам — сделай это перед финишем; если не можешь — всё равно пиши lint-clean код, копируя соседей.

## 7. DEFINITION OF DONE (must pass before you stop)
1. Изменены только запрошенные файлы; дифф минимален; код по замыслу проходит typecheck/run.
2. Нет выдуманных API; утилиты проекта переиспользованы; стиль совпадает с соседями.
3. Нет `any`, пустых catch, висячих промисов, секретов, `console.log`, `TODO`, мёртвого кода.
4. Проверены runtime-последствия: styles↔classes, emits/props, types/imports, cleanup.
5. Одна строка: какой главный риск ты учёл (например: «scoped CSS moved with child»).

Работа НЕ закончена, когда «structure matches the prompt», но селекторы/типы/emits несогласованы.
