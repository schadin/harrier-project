# Tauri-обёртка `src-tauri`

Обёртка превращает Matrix-ядро в десктопное приложение. Она создаёт окно, трей, IPC-мост и системную интеграцию. Логику Matrix держит [Rust-ядро](./rust-core.md). Другие блоки: [обзор](./README.md), [контракт ядра](./core-contract.md), [сборка](./build-and-delivery.md).

## Точка входа

`src/main.rs` вызывает `app_lib::run()`. Функция `run()` в `src/lib.rs` делает по порядку:

1. Запускает миграцию настроек из старого каталога.
2. Читает флаг single-instance из файла до старта Tauri.
3. Дополняет `NO_PROXY` и `no_proxy` адресами `localhost,127.0.0.1`.
4. Задаёт порт `44548` и собирает контекст.
5. Регистрирует `single_instance` первым плагином, если флаг включён. Повторный запуск открывает окно.
6. Регистрирует плагины `dialog`, `autostart`, `localhost`, `window-state`, `opener`, `notification`, `clipboard-manager`.
7. Кладёт в state `DesktopState` и `CoreState`.
8. Регистрирует 19 команд: `set_single_instance`, 4 команды трея, 14 команд `core_*`.
9. В `setup` создаёт окно и запускает приложение.

- Окно `main` строит `WebviewWindowBuilder`, а не `tauri.conf.json`.
- Новые окна перехватывает `on_new_window`: URL уходит во внешний opener, окно отклоняется.
- На macOS окно получает прозрачный заголовок.
- На Linux при `NIRI_SOCKET` окно стартует без декораций и тени.

## Модули

| Модуль | Назначение |
|--------|------------|
| `lib.rs` | Сборка приложения, регистрация плагинов, команд и окна |
| `core/mod.rs` | `CoreState`, команды `core_*`, регистрация подписок |
| `core/commands.rs` | Слой команд без Tauri, таблица `COMMANDS` |
| `core/channels.rs` | Реестр IPC-каналов с подсчётом подписчиков |
| `core/dto.rs` | Контракт IPC: каналы, аргументы, снимки, вход |
| `tray.rs` | Трей, меню, пресеты статусов, бейдж |
| `settings.rs` | Флаг single-instance в JSON-файле |
| `migrate.rs` | Копирование каталогов из `in.cinny.app` |
| `paths.rs` | Идентификатор приложения и XDG-пути |
| `menu.rs` | Нативное меню macOS. Отключено: `// mod menu;` |

## IPC-мост

```mermaid
sequenceDiagram
  participant UI as React (core-tauri)
  participant IPC as Tauri invoke
  participant CMD as CoreCommands
  participant REG as ChannelRegistry
  participant CORE as HarrierCore
  UI->>IPC: core_subscribe(stream, channel, args)
  IPC->>CMD: subscribe(...)
  CMD->>REG: subscribe(key, sink)
  REG->>CORE: listen(SnapshotStore)
  CORE-->>REG: Snapshot(revision, value)
  REG-->>UI: ChannelSnapshot через Channel
  UI->>IPC: core_unsubscribe(...)
  IPC->>REG: unsubscribe(key)
  REG-->>CORE: отмена последней подписки
```

- `CoreChannel` принимает значения `core:sync`, `core:rooms`, `core:room`, `core:timeline`.
- `ChannelKey` = канал плюс `roomId`.
- `ChannelRegistry` держит один listener ядра на пару «канал + комната».
- Первая подписка открывает канал, последняя закрывает.
- `ChannelSubscription` уменьшает счётчик в `Drop`.
- При закрытии канала таймлайна слой команд вызывает `release_timeline`.
- `ChannelSnapshot` содержит `revision` и JSON-значение. Токен и пароль в него не попадают.

## Команды

| Группа | Команды |
|--------|---------|
| Сессия | `core_discover`, `core_login_flows`, `core_login`, `core_restore`, `core_logout` |
| Sync | `core_start`, `core_stop`, `core_retry_sync` |
| Чтение | `core_room_list`, `core_room`, `core_timeline`, `core_paginate_backward` |
| Подписки | `core_subscribe`, `core_unsubscribe` |
| Трей | `set_desktop_settings`, `set_statuses`, `set_active_status`, `set_tray_icon` |
| Прочее | `set_single_instance` |

- Команды записи (`send_message`, `edit_message`, `redact`, `react`, `mark_read`, `set_typing`, `join_room`, `leave_room`) возвращают `Unsupported`.
- Эти заглушки не выведены в IPC.
- Ошибка `Unauthorized` закрывает все каналы.

## Состояние

| State | Содержимое |
|-------|------------|
| `CoreState` | `CoreCommands` и карта живых подписок `ChannelKey → ChannelSubscription` |
| `DesktopState` | Настройки трея, пресеты статусов, активный статус |

- `stop()` и `logout()` очищают подписки.
- Async-команды работают на Tokio runtime Tauri.

## Окно и режимы

| Аспект | Dev | Release |
|--------|-----|---------|
| Источник фронтенда | Vite `http://localhost:8080` | Статика `client/dist` |
| URL окна | `WebviewUrl::App` | `WebviewUrl::External("http://localhost:44548")` |
| Раздача | Vite | `tauri-plugin-localhost` |
| Devtools | Доступны | Нет |

- Порт `44548` задан дважды: в `lib.rs` и в capability `migrated.json`.
- `tauri-plugin-window-state` восстанавливает позицию и размер окна.
- Перехвата закрытия нет: трей только показывает окно.

## Трей и системная интеграция

- `TRAY_ID = "main-tray"`. Иконка берётся из `default_window_icon`.
- Меню: «Open Harrier», пресеты статусов с галочкой, «Quit».
- Левый клик открывает окно.
- Трей создаётся не при старте, а командами фронтенда.
- `single-instance` включается флагом `<app_data_dir>/single-instance.json`.
- Autostart вызывает фронтенд через `@tauri-apps/plugin-autostart`.
- Миграция копирует config и data без перезаписи. Маркер `migration.success` завершает её. Исходные каталоги остаются.

## Capabilities и разрешения

- `capabilities/desktop.json` даёт `global-shortcut:default` и `autostart:default` для окна `main`.
- `capabilities/migrated.json` помечен `local: true` и разрешает удалённой странице только `http://localhost:44548`.
- В нём перечислены права `core:*`, `fs:*`, `shell:*`, `http:default`, `process:*`, `os:*`, `dialog:*`, `notification:default`, `clipboard-manager:*`, `global-shortcut:*`.
- `opener` разрешает только `http://*` и `https://*`.
- Своё разрешение `desktop-tray` описано в `permissions/desktop-tray.toml`. Оно покрывает четыре команды трея.

Принцип: всё привязано к окну `main`, удалённой странице доступен только localhost, opener ограничен http(s).

Есть расхождение: права `fs`, `shell`, `http`, `process`, `os`, `global-shortcut` относятся к плагинам, которые `lib.rs` не регистрирует. Их команды недоступны. Список прав шире реальных возможностей.

## Конфигурация

- `productName: "Harrier"`, `mainBinaryName: "harrier"`, идентификатор `io.github.schadin.harrier`.
- `bundle.active: true`, `targets: "all"`.
- MSI задаёт баннеры и фрагмент `wix/per-user.wxs` с установкой per-user.
- CSP разрешает `ipc:` и `http://ipc.localhost`.
- Секций `app.windows`, `trayIcon` и `plugins` нет: окно и трей создаёт код.

## Тесты

| Файл | Что проверяет |
|------|---------------|
| `core/tests/bindings.rs` | `COMMANDS` совпадает с контрактом, экспорт равен `commands.ts` |
| `core/tests/channels.rs` | Начальный снимок, общий источник, refcount, `close_all` |
| `core/tests/commands.rs` | Начальные снимки, закрытие каналов, `Unsupported` для записи |
| `core/tests/serialization.rs` | camelCase, пропуск optional, отсутствие секретов, имена каналов |

`src/bin/export-core-bindings.rs` пишет `client/packages/core-tauri/src/generated/commands.ts`. CI сравнивает результат с файлом репозитория.

## Выводы

1. Обёртка тонкая: окно, трей, IPC и ОС-интеграция.
2. IPC типизирован через specta и tauri-specta. Заголовки команд лежат в репозитории.
3. Реестр каналов считает подписчиков и освобождает ресурсы ядра.
4. Окно и трей создаёт код, а не конфигурация.
5. Release раздаёт статику через localhost:44548, dev использует Vite:8080.
6. Core работает только на чтение.
7. Часть объявленных прав и зависимостей не имеет зарегистрированных плагинов. Это технический долг.
