# Design: Read-only ядро на matrix-rust-sdk (фаза 1 эпика #59)

## Context

Фаза 0 создала `@harrier/core`, `core-matrix-js` и общий контрактный сьют. React работает через `HarrierCore` и snapshots. Прямые обращения к `matrix-js-sdk` остались только в JS-адаптере.

Новая реализация должна повторить тот же внешний интерфейс. Она не должна переносить типы `matrix-sdk` в React. Эпик #59 запрещает гибрид из JS и Rust в одной конфигурации.

На 2 декабря 2026 года crates `matrix-sdk` и `matrix-sdk-ui` имеют версию 0.20.0. Их минимальная версия Rust — 1.96. Текущий `src-tauri` декларирует Rust 1.61, поэтому workspace требует обновления.

`tauri-specta` 2.0.0-rc.29 использует `specta` 2.0.0-rc.28. Эти версии фиксируем вместе. Зависимости с шифрованием и SQLite в фазу 1 не входят.

## Goals / Non-Goals

**Goals:**

- Создать независимый crate `harrier-core` с небольшим публичным интерфейсом.
- Поддержать discovery, вход, восстановление сессии, sync, logout, список комнат и чтение таймлайнов.
- Передавать в React только DTO и view-модели контракта.
- Генерировать TypeScript-типы фазы 1 из Rust и проверять их актуальность в CI.
- Выбирать движок одним build-time флагом без изменения потребителей `HarrierCore`.
- Прогонять один read-only профиль контрактных сценариев на JS и Rust.
- Сохранить JS-движок по умолчанию во всех релизных сборках.

**Non-Goals:**

- Отправка, редактирование, реакции, redaction, receipts, typing и uploads.
- Создание комнат, приглашения, moderation и изменение настроек комнат.
- Расшифровка, verification, backup и другой крипто-UX.
- Calls, threads, поиск, медиа и полный домен notifications.
- Registration, UIA и password reset в Rust-реализации фазы 1.
- SQLite offline store, миграция IndexedDB и перенос ключей JS-движка.
- UniFFI, мобильный клиент и удаление `matrix-js-sdk`.
- Изменение версии приложения и публикация релиза.

## Decisions

### D1. Cargo workspace объединяет `core` и `src-tauri`

Создаём `desktop/Cargo.toml` с members `core` и `src-tauri`. Crate `desktop/core` имеет package name `harrier-core`. Он экспортирует библиотеку `harrier_core`.

Workspace повышает `rust-version` до 1.96. CI продолжает использовать stable Rust. Разработчик запускает команды Cargo из `desktop/`. Они используют общий `Cargo.lock` и `target/`.

Workspace фиксирует `matrix-sdk` и `matrix-sdk-ui` на версии 0.20.0. Отключаем default features. Включаем только `rustls-aws-lc-rs`. Features `e2e-encryption` и `sqlite` отсутствуют.

Альтернатива с crate внутри `src-tauri` не подходит. Такое расположение смешивает ядро и desktop-обёртку. Отдельный репозиторий также не подходит по решению эпика.

### D2. `HarrierCore` скрывает SDK за одним session handle

Rust-модуль `HarrierCore` владеет `matrix_sdk::Client`, sync lifecycle и реестром timelines. Публичные методы принимают DTO и идентификаторы Matrix. Они возвращают DTO, snapshots или `CoreError`.

Внутренние модули разделяют ответственность:

- `session` отвечает за discovery, login, restore, logout и очистку сессии.
- `sync` управляет `SyncService` и состоянием `SyncView`.
- `rooms` строит `RoomSummaryView` и `RoomView`.
- `timeline` владеет timelines, pagination и проекцией `TimelineItem`.
- `views` содержит DTO и правила serde.
- `error` преобразует ошибки SDK и HTTP в `CoreError`.

Типы `matrix_sdk::Client`, `Room`, `Timeline` и Ruma events не покидают crate. Tauri не входит в зависимости crate. Юнит-тесты используют тот же публичный интерфейс, что и обёртка.

Альтернатива с отдельными публичными repository не подходит. Она раскрыла бы lifecycle и усложнила одновременное завершение задач.

### D3. Один actor управляет задачами и подписками

Tokio runtime из `src-tauri` выполняет async-задачи. `HarrierCore` хранит cancellation token и join handles. Повторный `start` не создаёт второй sync.

`stop`, `logout` и drop отменяют задачи sync, room list и timelines. Они также завершают подписки. Повторный вызов этих операций не создаёт побочных эффектов.

`matrix-sdk-ui::sync_service::SyncService` управляет sync. `RoomListService` даёт список комнат и поток изменений. Отсутствие sliding sync на сервере даёт понятную `CoreError` без JS fallback.

Альтернатива с ручным циклом `/sync` не подходит для фазы 1. Она дублирует lifecycle, который уже даёт SDK.

### D4. `matrix-sdk-ui` строит комнаты и timelines

Projector создаёт `matrix_sdk_ui::Timeline` с live focus для каждой комнаты. Начальные элементы и `VectorDiff` обновления попадают в один projector. Projector хранит текущий `TimelineView` и публикует новый snapshot после пакета изменений.

`paginateBackward` вызывает backward pagination SDK. Метод публикует обновление snapshot перед завершением. Повторные подписки на одну комнату используют один timeline и один набор SDK listeners.

Проекция поддерживает сообщения, state, encrypted, redacted и unsupported элементы. Она сохраняет стабильные `eventId`, `roomId`, sender и timestamp. Edit, reply и reactions используют данные SDK, если read-only профиль проверяет эти сценарии.

Projector показывает элементы `encrypted` без расшифровки. Фаза 1 не расшифровывает их и не выдаёт ложный текст ошибки.

Альтернатива с ручной обработкой сырых sync events не подходит. Она повторяет relations, redaction и ordering внутри Harrier.

### D5. Channels передают полные snapshots с revision

Tauri commands выполняют запросы и команды. Channels доставляют snapshots для sync, rooms, room и timeline. Каждый snapshot содержит `revision` и `value`. Revision монотонно возрастает.

Подписка сначала отправляет текущий snapshot. Затем channel отправляет только новые revisions. Команда unsubscribe и drop сессии освобождают ресурсы.

Адаптер `@harrier/core-tauri` хранит локальный `SnapshotStore` для каждого channel. Он вызывает `createSnapshotStore` из `@harrier/core`. Этот store сохраняет структурное общение и даёт React вызов `getSnapshot` без ожидания IPC.

Первый подписчик запускает IPC subscription. Последний подписчик отменяет её. До первого ответа store содержит безопасное начальное значение. Contract harness ждёт начальный snapshot перед assertions.

Полные snapshots проще delta-протокола и соответствуют текущему интерфейсу. Риск объёма данных снижают batching SDK, revision и структурное общение в JS.

### D6. Rust задаёт типы транспорта фазы 1

DTO фазы 1 получают `Serialize`, `Deserialize` и `specta::Type`. Правила serde повторяют текущий JSON контракта: camelCase, tagged unions и пропуск пустых optional полей.

`TimelineItem` использует `kind` как tag. `CoreError` передаётся как plain DTO. TypeScript-адаптер преобразует DTO в текущий класс `CoreError`.

Rust-модуль задаёт recursive `JsonValue` вместо свободного `any`. Транспорт передаёт идентификаторы Matrix строками. Rust не использует browser-only типы вроде `Blob`.

`specta-typescript` экспортирует общие DTO в `client/packages/core/src/generated/`. `tauri-specta` экспортирует команды в `client/packages/core-tauri/src/generated/`. Разработчик коммитит оба файла.

Команда `generate:core-types` запускает экспорт явно. Команда `check:core-types` сравнивает результат с репозиторием. Обычная сборка не изменяет исходники.

`@harrier/core` сохраняет рукописные `HarrierCore`, `SnapshotStore` и операции. Он импортирует DTO фазы 1 из generated-файла. TypeScript сохраняет рукописные типы будущих доменов до их переноса.

### D7. Composition root выбирает один runtime

Переменная `VITE_HARRIER_CORE_ENGINE` принимает `js` или `rust`. Значение по умолчанию — `js`. Vite заменяет условие во время сборки и позволяет tree shaking удалить другой adapter.

Новый модуль `client/src/client/runtime` предоставляет `AuthOperations`, `initClient` и session store. Все auth pages используют этот модуль вместо прямого `createAuthOperations` из `core-matrix-js`.

JS runtime вызывает текущие фабрики. Rust runtime вызывает `@harrier/core-tauri`. Обе ветки возвращают один `HarrierCore`. Runtime не смешивает вызовы двух движков.

Production build со значением `rust` возвращает ошибку конфигурации. Это исключает случайный выпуск read-only движка. Запрет снимет фаза 5.

### D8. `CoreSessionStore` разделяет сессии движков

Модуль `CoreSessionStore` работает синхронно. Текущие router loaders читают сессию синхронно. JS store использует текущие `cinny_*` ключи. Rust store использует отдельные `harrier_rust_*` ключи в localStorage.

Такой выбор сохраняет текущий routing и не требует async loader migration. Уровень защиты токена совпадает с текущим клиентом. Rust-режим работает только в dev.

После login UI сохраняет DTO сессии через активный store. `initClient` передаёт DTO в адаптер. Rust вызывает `matrix_auth().restore_session` и не читает JS stores.

Первый Rust-запуск не видит JS-сессию и требует новый вход. Logout удаляет только ключи активного движка. Change не переносит индексы IndexedDB и ключи шифрования.

Альтернатива с session file в Tauri не подходит для фазы 1. Она требует async переработки router и не улучшает критерий read-only.

### D9. Read-only capabilities управляют UI

`CoreCapabilities` получает `readOnly: boolean`. JS-адаптер возвращает `false`. Rust-адаптер возвращает `true` и сохраняет `calls`, `threads`, `crypto` равными `false`.

UI проверяет `readOnly` перед операциями записи. Он скрывает или отключает composer, edit, reactions, uploads, typing и room-management действия. Текущие guards для calls и crypto продолжают работать.

Адаптер реализует весь `HarrierCore` без no-op успехов. Неподдерживаемые команды возвращают `CoreError` с кодом `unsupported`. Чтение вне профиля также возвращает `unsupported`, а не фиктивные данные.

Snapshots, которые нужны для монтирования UI, получают пустые начальные значения. Корневой lifecycle не вызывает `crypto.refreshDevices` при `crypto=false`. Optional loaders пропускают недоступные домены.

### D10. Общие JSON-сценарии образуют read-only профиль

Команда переносит read-only сценарии в JSON-документы с номером версии. Каждый документ содержит profiles, sync fixtures, operations и ожидания snapshots или errors.

JS-runner исполняет документы через текущий `CoreContractHarness`. Rust-runner исполняет те же документы через публичный интерфейс `harrier-core`. Оба runner используют одинаковые ожидания и нормализацию JSON.

Rust-runner применяет fixtures через mock transport SDK. Он не вызывает внутренние mappers напрямую. Поэтому тесты проверяют lifecycle и публичные view-модели целиком.

Полный императивный Vitest-сьют остаётся обязательным для JS. Rust запускает только read-only профиль. Следующие фазы расширяют profiles без изменения формата движка.

Адаптер `core-tauri` получает отдельные tests с mock IPC. Rust commands получают tests сериализации и lifecycle. Реальный desktop smoke проверяет связку commands, Channels и React.

Альтернатива с дублированием ожиданий в Rust и TS не подходит. Она позволяет двум реализациям незаметно разойтись.

### D11. Rust нормализует ошибки и защищает секреты

`CoreError` сохраняет текущие code, message, retryable, HTTP status, errcode и retryAfterMs. Модуль ошибок преобразует HTTP 401 в `unauthorized` и завершает сессию. HTTP 429 сохраняет retry metadata.

SDK error enums не попадают в DTO. Логи не содержат access token, password или содержимое session DTO. Login response передаётся только по команде login и не пишется в tracing.

### D12. CI проверяет обе реализации без смены релиза

PR workflow запускает Cargo tests workspace и `check:core-types`. Отдельный job запускает read-only Rust-runner и полный JS-сьют. Матрица Tauri продолжает собирать JS release конфигурацию.

Сценарий интеграции против локального Synapse проверяет login, restore, rooms и timeline. Он использует только публичный Rust-интерфейс. Desktop smoke дополняет автоматические проверки перед закрытием #62.

Change сохраняет версию приложения. Команда не выполняет push без подтверждения пользователя.

## Risks / Trade-offs

- [MSRV 1.96 ускоряет обновление toolchain] → CI использует stable, а workspace фиксирует требование явно.
- [Release candidate `specta` может изменить формат] → точные версии и общий lockfile фиксируют совместимый набор.
- [Сервер не поддерживает sliding sync] → тест интеграции выявляет это, а UI получает ошибку в формате `CoreError`.
- [Полные snapshots нагружают IPC] → batching, revision и structural sharing ограничивают лишние обновления и рендеры.
- [Гонка при async-подписке] → безопасное начальное значение и ожидание первого snapshot делают поведение предсказуемым.
- [Утечка timelines и channels] → refcount в адаптере, idempotent unsubscribe и cancellation token ограничивают жизнь задач.
- [Read-only UI всё ещё вызывает запись] → capability tests и unsupported contract tests проверяют guards и отсутствие no-op успехов.
- [JSON-runner не покрывает реальный IPC] → mock IPC tests, Rust command tests и desktop smoke покрывают мост отдельно.
- [DTO двух языков разойдутся] → generated files и `check:core-types` блокируют расхождение в CI.
- [Отдельные session keys усложняют переключение] → чистый старт требует отдельные ключи; logout затрагивает только активный движок.

## Migration Plan

1. Зафиксировать baseline JS и собрать минимальный Cargo workspace на Linux, Windows и macOS.
2. Ввести DTO, serde fixtures, экспорт TypeScript и проверку generated files.
3. Реализовать discovery, login, restore, sync lifecycle и logout с Rust unit tests.
4. Реализовать room list и room snapshots через `RoomListService`.
5. Реализовать timeline snapshots и backward pagination через `matrix-sdk-ui`.
6. Добавить Tauri commands, Channels и `@harrier/core-tauri` с lifecycle tests.
7. Перевести composition root, auth pages и session store на единый runtime.
8. Добавить `readOnly` guards и проверить отсутствие записи в Rust-режиме.
9. Подключить общие JSON-сценарии к JS и Rust, затем добавить Synapse integration.
10. Прогнать полные проверки и desktop smoke. Обновить документацию и issue #62 после подтверждения пользователя.

Для отката разработчик возвращает `VITE_HARRIER_CORE_ENGINE=js`. Он откатывает локальные коммиты только с подтверждения пользователя. Он удаляет Rust session keys отдельно. Эти ключи не влияют на JS-сессию.

## Open Questions

Нет. Для #62 решение фиксирует read-only профиль сьюта. Rust задаёт view-модели и DTO, а TypeScript сохраняет рукописный интерфейс `HarrierCore`.
