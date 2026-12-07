# Rust-ядро `harrier-core`

Крейт `desktop/core` даёт Matrix-ядро Harrier. Он не зависит от Tauri и React. Другие блоки: [обзор](./README.md), [контракт ядра](./core-contract.md), [Tauri-обёртка](./desktop-shell.md), [потоки данных](./data-flow.md).

## Роль и границы

- Крейт создаёт и хранит клиент `matrix-sdk`, выполняет вход, restore и logout.
- Он управляет sliding sync и фоновыми задачами.
- Он строит view-модели комнат и таймлайна.
- Он ведёт историю через `/messages`.
- Он отдаёт состояние через `SnapshotStore` и `Subscription`.
- `src-tauri` добавляет только IPC-транспорт и реестр подписок. Подробности — в [Tauri-обёртке](./desktop-shell.md).

## Фасад и модули

`src/lib.rs` объявляет 10 публичных модулей и реэкспортирует ключевые типы:

```rust
pub use core::{CoreCapabilities, HarrierCore};
pub use error::{CoreError, CoreErrorCode};
pub use json::{JsonObject, JsonValue};
pub use snapshot::{Snapshot, SnapshotStore, Subscription};
pub use views::*;
```

```mermaid
flowchart TD
  UI["React / Tauri IPC"] --> HC["HarrierCore (core.rs)"]
  HC --> SM["SessionManager (session.rs)"]
  HC --> SC["SyncController (sync.rs)"]
  HC --> SS["SnapshotStore (snapshot.rs)"]
  HC --> RV["RoomViews + RoomListWatcher (rooms.rs)"]
  HC --> TL["Timelines (timeline.rs)"]
  SM --> SDK["matrix-sdk Client"]
  SC --> RL["matrix-sdk-ui RoomListService"]
  RV --> RL
  TL --> RLT["matrix-sdk-ui Timeline"]
  SS --> OUT["Snapshot + Subscription"]
```

| Модуль | Назначение |
|--------|------------|
| `core.rs` | Публичный handle `HarrierCore`, capabilities, методы сессии, sync, комнат и таймлайна |
| `session.rs` | Discovery, login flows, вход по паролю и токену, restore, logout |
| `sync.rs` | Запуск и остановка sliding sync, фазы `SyncView`, защита поколением |
| `snapshot.rs` | Снимок с ревизией, реестр слушателей, отмена подписки |
| `rooms.rs` | Список комнат, детали комнаты, счётчики непрочитанного, push-правила |
| `timeline.rs` | Live-лента, проекции событий, пагинация истории, реестр таймлайнов |
| `views.rs` | DTO контракта: сессия, комната, таймлайн, ошибки |
| `exports.rs` | Генерация TypeScript-типов через `specta` |
| `json.rs` | `JsonValue` и `JsonObject` вместо `serde_json::Value` |
| `error.rs` | `CoreError` и `CoreErrorCode`, маппинг HTTP-статусов |

## Главные механизмы

### Снимки и подписки

- `Snapshot<T>` хранит `revision: u64` и `value: T`.
- `SnapshotStore<T>` хранит текущий снимок и реестр слушателей.
- Новая подписка сразу получает текущий снимок.
- `publish` увеличивает ревизию и вызывает копии слушателей вне замка.
- `Subscription` отменяет подписку в `Drop`.
- Эта модель обслуживает sync, список комнат и таймлайн.

### Сессия

- `SessionManager` держит `Mutex<Option<Client>>`.
- `discover` читает `/.well-known/matrix/client` и `/_matrix/client/versions`.
- При 404 well-known берётся исходный адрес.
- `login_password` и `login_token` создают клиент и сохраняют его.
- `restore` собирает сессию из `LoginResponseView`.
- `logout` забирает клиент и вызывает `matrix_auth().logout()`.

### Синхронизация

- `SyncController` работает через `RoomListService` и sliding sync.
- Фазы: `Idle`, `Syncing`, `Prepared`, `Error`, `Stopped`.
- Без sliding sync ядро публикует `Error` и возвращает `Unsupported`.
- `generation: AtomicU64` отсекает старые задачи.
- `stop` увеличивает поколение, отменяет задачу и публикует `Stopped`.

### Комнаты

- `RoomListWatcher` читает `service.all_rooms()` и страницы по 500 записей.
- `RoomSummaryView` содержит имя, активность, членство, DM, пространство, непрочитанное и режим уведомлений.
- `RoomView` добавляет тему, шифрование, участников, версию, псевдоним, аватар, `via_servers` и `space_children`.
- `unread()` хранит последние ненулевые счётчики: SDK сбрасывает их при пропуске в sync.
- `install_push_rules_handler` читает override-правила: `dont_notify` → `Mute`, `notify` → `All`, иначе `Mentions`.

### Таймлайн

- `Timelines` держит одно хранилище, один `Timeline` и один набор слушателей на `roomId`.
- `project` разбирает правки, реакции, связи, thread root, статус отправки, удаления, метки прочтения и `unread_start_index`.
- `paginate` читает историю прямым запросом `/messages` с bearer-токеном.
- Пакет на 10 000 событий даёт не больше двух ревизий.
- `release` и `shutdown` отменяют задачи через `abort`.

### DTO и ошибки

- Все DTO выводят `specta::Type`.
- Структуры используют camelCase, коды ошибок — kebab-case.
- `Option`-поля пропускаются при `None`.
- Числа `u64`/`i64` помечены `specta_typescript::Number`, чтобы TS не получал `bigint`.
- `TimelineItem` — tagged union по полю `kind`.
- `CoreErrorCode`: `unknown`, `network`, `unauthorized`, `forbidden`, `not-found`, `invalid-request`, `conflict`, `rate-limited`, `unsupported`, `cancelled`.
- Пароль, access token и JSON сессии не попадают в логи. Это проверяет `tracing_redaction.rs`.

## Асинхронность и жизненный цикл

```text
new ──> login_* / restore ──> start ──> Syncing ──> Prepared
                                  │
                                  ├──> stop ──> Stopped
                                  ├──> retry_sync (повторный start)
                                  ├──> logout
                                  └──> shutdown / Drop
```

- Задачи запускает `tokio::spawn`, отменяет `JoinHandle::abort()`.
- Короткие критические секции защищает `std::sync::Mutex`.
- Операции start/stop и публикацию таймлайна защищает `tokio::sync::Mutex`.
- `Drop` останавливает задачи, если `Arc` последний. `shutdown()` делает это явно.

## Тесты

| Файл | Что проверяет |
|------|---------------|
| `tests/contract/` | Профили `auth`, `rooms`, `timeline` на wiremock через публичный API |
| `auth_discovery.rs`, `auth_login.rs` | Discovery, вход, restore, коды ошибок |
| `lifecycle.rs` | Фазы sync, stop, retry, logout, drop, shutdown |
| `rooms.rs` | Список и детали комнат, непрочитанное, инкрементальный sync |
| `timeline.rs` | Проекции, метки прочтения, шифрованные события, пагинация |
| `dto_serde.rs`, `timeline_item.rs`, `json_value.rs` | JSON-форма DTO и round-trip |
| `specta_export.rs` | Стабильность TS-экспорта и совпадение с `core.ts` |
| `check_core_types.rs` | Проверка устаревших типов |
| `dependencies.rs` | Версии SDK, запрет Tauri/React и браузерных типов в API |
| `rooms_compile.rs` | Публичный API без SDK и Ruma |
| `synapse.rs` | Живой Synapse при `HARRIER_SYNAPSE_URL` |
| `tracing_redaction.rs` | Отсутствие секретов в логах |

## Зависимости

| Зависимость | Роль |
|-------------|------|
| `matrix-sdk = 0.20.0` | Клиент Matrix: HTTP, auth, комнаты, события, кеш |
| `matrix-sdk-ui = 0.20.0` | `RoomListService` и `Timeline` |
| `specta`, `specta-serde`, `specta-typescript` | Схемы DTO и TS-типы |
| `serde`, `serde_json` | Сериализация и разбор ответов |
| `tokio`, `futures-util` | Задачи, каналы, потоки sync и timeline |
| `tracing` | Логи без секретов |
| `thiserror` | Объявлен, но в текущем `src/` не используется |

SDK закреплён на версии 0.20.0. Тест `dependencies.rs` следит за версией и набором features.

## Выводы

1. Один фасад `HarrierCore` скрывает `matrix-sdk`, Ruma и детали задач.
2. Единая модель доставки — снимок с ревизией и подписка.
3. Sync работает только на sliding sync. Без него ядро честно возвращает `Unsupported`.
4. Таймлайн проецирует SDK в собственные DTO, а историю тянет прямыми запросами.
5. DTO повторяют JS-контракт, а TypeScript-типы генерирует Rust.
6. Крейт объявлен read-only. Команды записи возвращают `unsupported`.
7. Граница с `src-tauri` проходит по IPC: ядро отдаёт `SnapshotStore`, обёртка превращает их в каналы.
