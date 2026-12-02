# Read-only ядро на matrix-rust-sdk (фаза 1 эпика #59)

## Why

Фаза 0 перевела React на `@harrier/core`, но единственная реализация всё ещё использует `matrix-js-sdk`. Задача [#62](https://github.com/schadin/harrier-project/issues/62) добавляет Rust-реализацию и проверяет заменяемость движка без изменения React. Эта фаза создаёт основу для офлайн-режима и будущего мобильного клиента.

## What Changes

- Change создаёт crate `harrier-core` без зависимостей от Tauri и React.
- Ядро реализует вход, восстановление сессии, синхронизацию, список комнат и чтение таймлайнов через `matrix-rust-sdk`.
- Обёртка `src-tauri` добавляет Tauri commands для запросов и Channels для подписок на snapshots.
- Rust задаёт общие view-модели, DTO и ошибки. `specta` создаёт TypeScript-типы из Rust.
- `@harrier/core` сохраняет рукописный интерфейс `HarrierCore` и импортирует эти типы вместо ручных дубликатов.
- Новый адаптер `@harrier/core-tauri` реализует `HarrierCore` через Tauri commands и Channels.
- Единый build-time флаг выбирает JS- или Rust-движок. Гибридная конфигурация отсутствует.
- Контрактный сьют получает read-only профиль. Rust проходит этот профиль, а JS продолжает проходить полный сьют.
- Rust сообщает ограничения через capabilities. UI отключает операции записи, которые текущий движок не поддерживает.
- Rust-движок остаётся dev-only. Релизные сборки используют JS-движок до фазы 5.

## Capabilities

### New Capabilities

Нет.

### Modified Capabilities

- `core`: добавляет требования к Rust-реализации, read-only профилю, генерации типов, Tauri-мосту и выбору движка.

## Impact

- **Код**: `desktop/core/`, `desktop/src-tauri/`, `desktop/client/packages/core/`, `desktop/client/packages/core-tauri/` и `desktop/client/packages/core-contract-tests/`.
- **React**: composition root, обработка capabilities и отключение недоступных действий.
- **Зависимости**: Cargo workspace, `matrix-sdk` из проекта matrix-rust-sdk, Tokio, Serde, `specta` и `tauri-specta`.
- **Проверки**: Rust unit tests, read-only contract tests, полный JS-сьют, typecheck, lint и сборки клиента.
- **CI**: проверка Rust-ядра, типов из генератора и read-only профиля наряду с текущими проверками JS-движка.
- **Данные**: пользователь входит заново. Change не переносит IndexedDB и ключи JS-движка.
- **Вне объёма**: запись, крипто-UX, звонки, threads, SQLite offline store, удаление `matrix-js-sdk` и веб-legacy.
- **Релиз**: change сохраняет текущий выпуск и версию приложения. Разработчик не выполняет push без команды пользователя.
