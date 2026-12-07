# Запись на Rust-ядре (фаза 2 эпика #59)

## Why

Фаза 1 дала read-only ядро. На Rust-движке нельзя ответить, отредактировать сообщение или прикрепить файл. Без записи ядро не пригодно для работы. Задача [#63](https://github.com/schadin/harrier-project/issues/63) закрывает этот разрыв для комнат без шифрования.

## What Changes

- `harrier-core` получает команды записи: отправка, edit, reaction, redaction, reply, thread reply, метки прочтения, typing и presence.
- Ядро получает очередь отправки с ретраями и наблюдаемыми статусами. Очередь живёт в памяти до фазы 4.
- Загрузка файлов получает прогресс и отмену. Медиа-скачивание, миниатюры и превью ссылок входят в объём.
- Threads входят в объём. Ядро сообщает о них через capabilities.
- `CoreCapabilities` получает набор поддерживаемых поверхностей записи. UI включает только их.
- Отправка в комнату с шифрованием без крипто возвращает `unsupported` и не шлёт открытый текст.
- Ядро получает супервизор задач: перезапуск после сбоя, отмену и тесты падения.
- Команда прогоняет общий write-профиль контракта на JS и Rust.
- Change расширяет Tauri commands, Channels и адаптер `@harrier/core-tauri`.
- **BREAKING**: `CoreCapabilities` получает обязательный список поверхностей записи.
- Rust-движок остаётся dev-only. JS-движок остаётся по умолчанию.

Вне объёма:
- Шифрование, крипто-UX и миграция ключей.
- Уведомления и поиск.
- Офлайн-хранилище и keyring.
- Calls и удаление `matrix-js-sdk`.
- Fallback на обычный sync.
- Пересмотр границы представления.

## Capabilities

### New Capabilities

Нет.

### Modified Capabilities

- `core`: добавляет требования к записи Rust-ядра, медиа, threads, супервизору задач, capabilities поверхностей и общему write-профилю.

## Impact

- **Код**: `desktop/core/`, `desktop/src-tauri/`, `desktop/client/packages/core/`, `desktop/client/packages/core-tauri/`, `desktop/client/packages/core-contract-tests/`, React guards.
- **Зависимости**: features `matrix-sdk` для медиа и threads, Tokio и Serde.
- **Проверки**: Rust unit tests, write-профиль на JS и Rust, интеграция с Synapse, typecheck, lint и сборки клиента.
- **Данные**: миграции нет. Rust-сессия остаётся отдельной от JS.
- **Релиз**: версию приложения не меняем. Push и коммиты требуют подтверждения пользователя.
