# Tasks: Read-only ядро на matrix-rust-sdk (фаза 1 эпика #59)

## 1. Baseline и Cargo workspace

- [x] 1.1 Зафиксируйте baseline `npm test`, typecheck, lint, client build и `cargo test` в issue #62
- [x] 1.2 Создайте `desktop/Cargo.toml` с members `core` и `src-tauri`. Сохраните рабочие команды Tauri
- [x] 1.3 Создайте `desktop/core/Cargo.toml` и `desktop/core/src/lib.rs`. Проверьте `cargo test --workspace`
- [x] 1.4 Установите `rust-version = 1.96`. Зафиксируйте `matrix-sdk` и `matrix-sdk-ui` на 0.20.0 без default features
- [x] 1.5 Включите только `rustls-aws-lc-rs`. Проверьте отсутствие `e2e-encryption`, SQLite и Tauri в `harrier-core`
- [x] 1.6 Обновите пути `target/` в скриптах и workflows после перехода к общему Cargo workspace
- [x] 1.7 Проверьте сборку минимального workspace на Linux, Windows и macOS через CI

## 2. DTO и генерация TypeScript

- [x] 2.1 Добавьте failing serde tests для `JsonValue`, идентификаторов, `CoreError` и базовых snapshots в `desktop/core/tests/`
- [x] 2.2 Реализуйте DTO в `core/src/views.rs` и `core/src/error.rs`. Сохраните camelCase и optional поля контракта
- [x] 2.3 Добавьте serde tests для tagged `TimelineItem`. Проверьте JSON-совместимость с текущими TypeScript fixtures
- [x] 2.4 Реализуйте recursive `JsonValue` без `any` и browser-only типов в Rust DTO
- [x] 2.5 Добавьте `specta` 2.0.0-rc.28 и экспорт DTO в `client/packages/core/src/generated/`
- [x] 2.6 Добавьте команды `generate:core-types` и `check:core-types`. Проверьте ошибку при расхождении generated-файлов
- [x] 2.7 Переведите DTO фазы 1 в `@harrier/core` на generated-файлы. Сохраните рукописные `HarrierCore` и `SnapshotStore`
- [x] 2.8 Обновите dependency tests. Проверьте отсутствие Tauri, React и Matrix SDK в публичных DTO

## 3. Auth и lifecycle Rust-ядра

- [x] 3.1 Добавьте failing tests discovery и login flows через mock HTTP. Реализуйте `core/src/session.rs`
- [x] 3.2 Добавьте failing tests входа по паролю и token. Реализуйте преобразование ответов в session DTO
- [x] 3.3 Добавьте failing tests восстановления сессии через `matrix_auth().restore_session`. Реализуйте restore
- [x] 3.4 Добавьте failing tests `start`, `stop` и повторного `start`. Реализуйте lifecycle на `SyncService`
- [x] 3.5 Реализуйте cancellation token и join handles для sync. Проверьте завершение задач после `stop` и drop
- [x] 3.6 Добавьте failing tests logout и отзыва сессии. Реализуйте очистку сессии и завершение подписок
- [x] 3.7 Добавьте tests преобразования HTTP 401 и 429 в `CoreError`. Сохраните retry metadata
- [x] 3.8 Добавьте tracing tests. Проверьте отсутствие access token, password и session DTO в логах

## 4. Sync и комнаты

- [x] 4.1 Добавьте failing tests initial sync для joined, invited и left комнат. Подключите `RoomListService`
- [x] 4.2 Реализуйте проекцию `RoomSummaryView` в `core/src/rooms.rs`. Проверьте стабильные `roomId` и membership
- [x] 4.3 Добавьте tests direct, space, room type, unread и empty-room timestamp. Реализуйте эти поля
- [x] 4.4 Добавьте tests `RoomView` для topic, encryption и room version. Реализуйте проекцию деталей комнаты
- [x] 4.5 Добавьте failing tests incremental sync для имени и membership. Реализуйте обновления snapshots
- [x] 4.6 Проверьте monotonic revision и сохранение других комнат после incremental sync
- [x] 4.7 Добавьте test ошибки sync без JS fallback. Опубликуйте `SyncView.error` и `CoreError`
- [x] 4.8 Проверьте публичный интерфейс rooms через compile test без типов `matrix-sdk` и Ruma

## 5. Timeline и pagination

- [x] 5.1 Добавьте failing tests live сообщений, state и redaction. Подключите `matrix_sdk_ui::Timeline`
- [x] 5.2 Реализуйте projector в `core/src/timeline.rs`. Проверьте порядок элементов и стабильные идентификаторы
- [x] 5.3 Добавьте tests formatted body, attachments, reply, edit и reactions. Реализуйте эти проекции
- [x] 5.4 Добавьте tests read markers и readers без команд записи. Реализуйте чтение receipt data
- [x] 5.5 Добавьте tests encrypted и unsupported events. Исключите текст сообщения и ложный статус расшифровки
- [x] 5.6 Добавьте failing tests backward pagination. Реализуйте `paginateBackward` и `hasBackwardHistory`
- [x] 5.7 Добавьте tests общего timeline для повторных подписок. Реализуйте один набор SDK listeners на комнату
- [x] 5.8 Проверьте отмену timeline tasks после последнего unsubscribe, `stop`, logout и drop
- [x] 5.9 Добавьте test пакета из 10k events. Проверьте batching и отсутствие промежуточных revisions внутри пакета

## 6. Общий read-only профиль контракта

- [x] 6.1 Определите versioned JSON schema для profiles, fixtures, operations и ожиданий в `core-contract-tests`
- [x] 6.2 Добавьте validation tests schema и ошибки при неизвестной версии документа
- [x] 6.3 Реализуйте JS-runner через текущий `CoreContractHarness`. Подключите runner к полному Vitest-сьюту
- [x] 6.4 Реализуйте Rust-runner в `core/tests/` через mock transport и публичный `HarrierCore`
- [x] 6.5 Перенесите auth read-only сценарии в JSON. Прогоните их на JS и Rust
- [x] 6.6 Перенесите rooms read-only сценарии в JSON. Прогоните их на JS и Rust
- [x] 6.7 Перенесите timeline read-only сценарии в JSON. Прогоните их на JS и Rust
- [x] 6.8 Добавьте сценарии `unsupported` для записи. Проверьте их на Rust без write requests
- [x] 6.9 Прогоните полный текущий JS-сьют. Подтвердите отсутствие регрессий после переноса сценариев

## 7. Tauri commands и Channels

- [x] 7.1 Добавьте managed state `HarrierCore` и общий Tokio runtime в `desktop/src-tauri/src/core/`
- [x] 7.2 Реализуйте commands discovery, login, restore, start, stop, retry sync и logout через публичный crate
- [x] 7.3 Реализуйте commands для sync, rooms, room details и backward pagination
- [x] 7.4 Добавьте failing tests начального Channel snapshot и следующих revisions. Реализуйте subscriptions
- [x] 7.5 Реализуйте refcount subscriptions и команду unsubscribe. Проверьте освобождение resources
- [x] 7.6 Проверьте завершение Channels после stop, logout, drop и ошибки сессии
- [x] 7.7 Добавьте serialization tests команд и Channels. Исключите SDK types и секреты из payloads и логов
- [x] 7.8 Подключите `tauri` feature `specta` и `tauri-specta` 2.0.0-rc.29. Экспортируйте привязки команд
- [x] 7.9 Сохраните command bindings в `client/packages/core-tauri/src/generated/`. Подключите их к `check:core-types`

## 8. TypeScript-адаптер `@harrier/core-tauri`

- [x] 8.1 Создайте `client/packages/core-tauri/`. Подключите package exports, TypeScript, Vitest и Prettier
- [x] 8.2 Добавьте mock IPC transport и tests `AuthOperations`. Реализуйте discovery, login flows и login
- [x] 8.3 Реализуйте session lifecycle адаптера и преобразование error DTO в класс `CoreError`
- [x] 8.4 Добавьте failing tests начального snapshot и subscription race. Реализуйте remote `SnapshotStore`
- [x] 8.5 Реализуйте sync, rooms и room stores через Channels и `createSnapshotStore`
- [x] 8.6 Реализуйте timeline stores и `paginateBackward`. Дождитесь начального snapshot в contract harness
- [x] 8.7 Добавьте tests refcount и последнего unsubscribe. Реализуйте отмену IPC subscription
- [x] 8.8 Реализуйте полный `HarrierCore` с безопасными начальными snapshots и ошибками `unsupported` вне профиля
- [x] 8.9 Добавьте `readOnly` в `CoreCapabilities`. Верните `true` для Rust и `false` для JS
- [x] 8.10 Проверьте structural sharing, monotonic revision и отсутствие уведомлений после unsubscribe

## 9. Composition root и сессии

- [x] 9.1 Определите тип `VITE_HARRIER_CORE_ENGINE` и tests parser для `js`, `rust` и ошибочных значений
- [x] 9.2 Реализуйте `client/src/client/runtime/` с единым выбором AuthOperations, `initClient` и session store
- [x] 9.3 Добавьте tests production build с `rust`. Реализуйте ошибку конфигурации до выпуска артефактов
- [x] 9.4 Добавьте tests default JS и dev Rust. Проверьте вызовы только одного движка в каждой сборке
- [x] 9.5 Реализуйте `CoreSessionStore` с `cinny_*` для JS и `harrier_rust_*` для Rust
- [x] 9.6 Добавьте tests чистого старта Rust и logout. Проверьте сохранность JS-сессии
- [x] 9.7 Переведите `ClientRoot`, Router и `index.tsx` на активный session store
- [x] 9.8 Переведите auth pages на runtime. Удалите прямые импорты `createAuthOperations` из `core-matrix-js`
- [x] 9.9 Переведите login completion на активный store. Проверьте восстановление сессии после reload
- [x] 9.10 Обновите boundary tests. Проверьте отсутствие `matrix-js-sdk` в `core-tauri` и runtime Rust-ветки

## 10. Read-only UI

- [x] 10.1 Добавьте tests capabilities для JS и Rust. Проверьте `readOnly`, `calls`, `threads` и `crypto`
- [x] 10.2 Отключите `crypto.refreshDevices` и optional loaders при отсутствии соответствующих capabilities
- [x] 10.3 Добавьте UI tests и guards для composer, edit, reactions, redaction и uploads
- [x] 10.4 Добавьте UI tests и guards для typing, receipts и пользовательского presence
- [x] 10.5 Добавьте UI tests и guards для create/join/leave, moderation и настроек комнат
- [x] 10.6 Проверьте отображение `CoreError unsupported` при прямом вызове без write request
- [x] 10.7 Прогоните UI tests с `readOnly=false`. Подтвердите текущее поведение JS-движка

## 11. Synapse и CI

- [x] 11.1 Добавьте конфигурацию локального Synapse и тестовый аккаунт для read-only интеграции
- [x] 11.2 Добавьте test интеграции login, restore, initial sync и список комнат через `harrier-core`
- [x] 11.3 Добавьте test интеграции live timeline, pagination и encrypted event через `harrier-core`
- [x] 11.4 Подключите Cargo workspace tests, `check:core-types` и оба read-only runner к PR workflow
- [x] 11.5 Сохраните полный JS-сьют и Tauri release build с `VITE_HARRIER_CORE_ENGINE=js` в обязательных проверках

## 12. Финальная верификация и документация

- [x] 12.1 Прогоните `cargo fmt --check`, `cargo clippy --workspace -- -D warnings` и `cargo test --workspace`
- [x] 12.2 Прогоните полный `npm test`, read-only Rust-runner, typecheck, lint и client build
- [x] 12.3 Проверьте `generate:core-types` и `check:core-types` после чистого checkout без ручных правок generated-файлов
- [ ] 12.4 Выполните Rust desktop smoke: вход, restore, комнаты, live timeline, pagination и encrypted elements
- [ ] 12.5 Проверьте read-only UI и сетевой журнал в smoke. Убедитесь, что UI блокирует запись и не отправляет write requests
- [ ] 12.6 Выполните JS desktop smoke. Подтвердите отсутствие регрессий записи, crypto, media, calls и threads
- [x] 12.7 Соберите Tauri release с JS-движком. Сравните версию приложения с baseline
- [x] 12.8 Обновите `client/packages/README.md` и developer docs для crate, runtime, генерации и contract profiles
- [x] 12.9 Спросите пользователя о записи в основные README и о локальных коммитах. Не выполняйте push
- [x] 12.10 Обновите issue #62 результатами и ограничениями. Выполните `openspec validate core-rust-readonly --strict`
