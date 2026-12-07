# Доменная модель

Проект делит функциональность на домены. Домен здесь равен bounded context. Главные спецификации лежат в `openspec/specs/<домен>/spec.md`. Изменения лежат в `openspec/changes/<имя>/` и несут delta-спеку. Другие блоки: [обзор](./README.md), [архитектурные решения](./decisions.md), [веб-клиент](./react-client.md), [Rust-ядро](./rust-core.md).

README перечисляет 7 доменов. `AGENTS.md` и `openspec/config.yaml` перечисляют 9. Домен `core` появился позже. Домены `rich-text` и `agent-access` ещё ждут архивации изменений.

## Состав доменов

| Домен | Назначение | Слой реализации |
|-------|------------|------------------|
| [appearance](../../openspec/specs/appearance/spec.md) | Брендинг, темы Dracula/Alucard, иконки | React-клиент, Tauri-обёртка |
| [command-palette](../../openspec/specs/command-palette/spec.md) | Быстрый переход, команды, история, непрочитанные чаты | React-клиент |
| [core](../../openspec/specs/core/spec.md) | Контракт между UI и движком Matrix | Пакеты контракта, Rust-ядро, Tauri-обёртка |
| [delivery](../../openspec/specs/delivery/spec.md) | Сборка, публикация, i18n, версии | Инфраструктура |
| [desktop-integration](../../openspec/specs/desktop-integration/spec.md) | Трей, Niri, миграция, окно, автозапуск | Tauri-обёртка, React-клиент |
| [dstaskbot](../../openspec/specs/dstaskbot/spec.md) | Команды и карточки Matrix-бота задач | React-клиент |
| [messaging](../../openspec/specs/messaging/spec.md) | Статусы, прочтения, вложения, E2EE, черновики | React-клиент, контракт |
| [notifications](../../openspec/specs/notifications/spec.md) | Системные уведомления и превью | React-клиент, Tauri-обёртка |
| [presence](../../openspec/specs/presence/spec.md) | Присутствие и кастомный статус | React-клиент, контракт |
| [spaces](../../openspec/specs/spaces/spec.md) | Иерархия пространств, сортировка, навигация | React-клиент, контракт |

## Ключевые границы

- **appearance.** Брендинг лежит в исходниках. Сборка не применяет и не откатывает патчи. Тема задаёт палитру и подсветку Prism.
- **command-palette.** Одно модальное окно открывает Ctrl/Cmd+P на любом экране. Шорткаты сравнивают по `event.code`, поэтому раскладка не ломает их. История хранит 10 элементов в `harrier_palette_recent`.
- **core.** UI видит только view-модели, команды и immutable snapshots. Прямой импорт `matrix-js-sdk` разрешён только в `core-matrix-js`. Это правило проверяет lint.
- **delivery.** Десктоп собирают три job'а `tauri.yml`. Веб-клиент отдельно выходит на GitHub Pages из `schadin/harrier`. Версия десктопа меняется только командой пользователя.
- **desktop-integration.** Трей показывает бейдж непрочитанного. Под Niri окно прячет заголовок. Миграция копирует настройки из `in.cinny.app` без удаления и без перезаписи.
- **dstaskbot.** Вся функция opt-in. Бот отвечает структурированным конвертом `ru.ds_core.bot` с текстовым fallback. Служебные сообщения сворачиваются, но не в личке с обычным пользователем.
- **messaging.** В Direct показываются `Check`, `CheckTwice`, `Clock`, `Cross`. В группах только `Clock` и `Cross`. Счётчик непрочитанного пересчитывает одна функция `recomputeRoom`.
- **notifications.** Уведомление получает только live-событие при `SYNCING`. Заголовок `tag` равен `roomId`, поэтому дубли склеиваются. E2EE-превью ждёт расшифровки, таймер 5 с.
- **presence.** Статус идёт через `status_msg`: emoji и текст до 60 символов. После перезапуска клиент явно запрашивает presence. Приоритет у сервера, клиент не навязывает `online`.
- **spaces.** Сортировка Manual / A–Z / Z–A / Newest / Oldest хранится в account data `in.cinny.spaces_sort`. Режим без записи наследует `roomSortDefault`. Подпространства не сортируются.

## Активные изменения

| Изменение | Issue | Задачи | Затронутые домены |
|-----------|-------|--------|-------------------|
| [add-message-tables](../../openspec/changes/add-message-tables/proposal.md) | #70 | 2 из 31 | Новый `rich-text` |
| [core-rust-readonly](../../openspec/changes/core-rust-readonly/proposal.md) | #62 | 90 из 100 | `core` |
| [mcp-agent-access](../../openspec/changes/mcp-agent-access/proposal.md) | #68 | 0 из 54 | Новый `agent-access`, настройки DsTaskBot |

- **add-message-tables.** Таблицы в сообщениях: рендер `formatted_body`, отправка GFM pipe-таблиц, сохранение таблицы при правке. Меняется только `desktop/client`.
- **core-rust-readonly.** Read-only Rust-ядро на `matrix-rust-sdk`. Остался раздел 12: финальная проверка `fmt`, `clippy`, `test`, smoke и документация.
- **mcp-agent-access.** MCP-сервер для управления запущенной сессией. Задуманы loopback на порту 44660, bearer-токен, группы прав и подтверждение записи.

## Процесс OpenSpec

```text
propose ──> apply ──> archive
   │           │          │
   ▼           ▼          ▼
proposal     tasks.md   changes/archive/<дата>-<имя>/
design.md    [x] шаги   синхронизация openspec/specs/
specs/                   │
(delta)                  ▼
                    главные спецификации
```

- **propose** создаёт `proposal.md`, `design.md`, `tasks.md` и delta-спеку.
- **apply** реализует задачи и отмечает `[x]` в `tasks.md`.
- **archive** переносит изменение в архив и обновляет главные спецификации.
- **explore** исследует задачу без реализации.
- **sync** переносит delta-спеку в главные спецификации без архивации.
- Slash-команды лежат в `.opencode/commands/opsx-*.md`.
- Скиллы агента лежат в `.opencode/skills/openspec-*/SKILL.md`.

## Выводы

1. Один домен имеет одну спецификацию, а код домена живёт в одном или двух слоях.
2. Контракт `core` отделяет React от движка Matrix. Перевод на Rust идёт по фазам.
3. Три активных изменения идут независимо: rich-text, Rust-ядро, MCP-доступ.
4. Delta-спеки не меняют главные спецификации до архивации.
5. Инвариант протокола ограничивает дизайн штатными механизмами Matrix.
