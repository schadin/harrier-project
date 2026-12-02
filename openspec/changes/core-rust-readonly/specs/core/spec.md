# Delta: Core Contract Specification

## ADDED Requirements

### Requirement: Независимое Rust-ядро

Система SHALL предоставлять crate `harrier-core` без зависимостей от Tauri и React. Публичный интерфейс crate MUST NOT экспортировать типы `matrix-sdk` или Ruma.

#### Scenario: Проверка зависимостей crate

- **WHEN** сборщик проверяет зависимости `harrier-core`
- **THEN** сборщик компилирует crate без Tauri и React

#### Scenario: Проверка публичного интерфейса crate

- **WHEN** потребитель вызывает публичный интерфейс `harrier-core`
- **THEN** он использует DTO и идентификаторы Matrix без типов `matrix-sdk` и Ruma

### Requirement: Аутентификация и сессия Rust

Rust-ядро SHALL поддерживать discovery, login flows, вход по паролю и token, восстановление сессии, start/stop sync и logout. Операции MUST возвращать DTO контракта и `CoreError`.

#### Scenario: Вход через Rust

- **WHEN** пользователь вводит верные credentials через Rust runtime
- **THEN** ядро возвращает session DTO и позволяет запустить sync

#### Scenario: Восстановление сессии Rust

- **WHEN** пользователь передаёт session DTO ранее сохранённой Rust-сессии
- **THEN** ядро восстанавливает `matrix-sdk` session и публикует готовность auth

#### Scenario: Завершение Rust-сессии

- **WHEN** пользователь выполняет logout или сервер отзывает сессию
- **THEN** ядро останавливает sync, завершает подписки и очищает локальную Rust-сессию

### Requirement: Синхронизация и комнаты Rust

Rust-ядро SHALL публиковать `SyncView`, `RoomSummaryView` и `RoomView` после initial и incremental sync. Snapshots MUST сохранять стабильные идентификаторы. Revision MUST монотонно возрастать.

#### Scenario: Initial sync комнат

- **WHEN** Rust-ядро получает initial sync с joined, invited и left комнатами
- **THEN** rooms snapshots содержат membership и view-модели этих комнат

#### Scenario: Incremental sync комнаты

- **WHEN** incremental sync меняет имя или membership одной комнаты
- **THEN** rooms snapshots обновляют эту комнату и увеличивают revision

#### Scenario: Ошибка sync

- **WHEN** сервер не поддерживает sync-механизм ядра или завершает sync с ошибкой
- **THEN** `SyncView` содержит error, а потребитель получает `CoreError` без JS fallback

### Requirement: Чтение таймлайна Rust

Rust-ядро SHALL предоставлять live `TimelineView`, backward pagination и view-модели `TimelineItem`. Проекция MUST сохранять стабильные `eventId`, `roomId`, sender и timestamp.

#### Scenario: Live timeline

- **WHEN** sync добавляет сообщение, state или redaction в открытую комнату
- **THEN** timeline публикует соответствующий `TimelineItem` с новым revision

#### Scenario: Backward pagination

- **WHEN** потребитель запрашивает страницу истории назад
- **THEN** ядро добавляет старые события перед текущими элементами и обновляет `hasBackwardHistory`

#### Scenario: Событие без расшифровки

- **WHEN** timeline содержит encrypted event в фазе 1
- **THEN** ядро возвращает элемент `encrypted` без текста сообщения и статуса успешной расшифровки

### Requirement: Tauri commands и Channels ядра

Обёртка `src-tauri` SHALL вызывать Rust-ядро через Tauri commands и доставлять snapshots через Channels. Она MUST завершать задачи после unsubscribe, stop и logout.

#### Scenario: Начальная подписка

- **WHEN** TypeScript-адаптер открывает Channel для rooms или timeline
- **THEN** обёртка сначала отправляет текущий snapshot с revision

#### Scenario: Обновление подписки

- **WHEN** Rust-ядро публикует новый snapshot
- **THEN** Channel отправляет его TypeScript-адаптеру с большим revision

#### Scenario: Последний unsubscribe

- **WHEN** последний потребитель отменяет подписку на timeline
- **THEN** адаптер вызывает unsubscribe, а обёртка освобождает subscription resources

### Requirement: Генерация TypeScript-типов из Rust

Rust SHALL задавать DTO и view-модели фазы 1. `specta` SHALL создавать TypeScript-типы. `@harrier/core` MUST сохранять рукописный интерфейс `HarrierCore` и `SnapshotStore`.

#### Scenario: Использование типов из генератора

- **WHEN** TypeScript-потребитель читает DTO фазы 1 из `@harrier/core`
- **THEN** он получает типы из Rust без ручных дубликатов и зависимостей Tauri

#### Scenario: Расхождение Rust и TypeScript

- **WHEN** разработчик меняет Rust DTO без обновления generated-файлов
- **THEN** проверка `check:core-types` сообщает об ошибке в CI

#### Scenario: Совместимость JSON

- **WHEN** serde обрабатывает fixture с tagged union или optional полем
- **THEN** JSON сохраняет имена и форму текущего контракта TypeScript

### Requirement: Выбор движка во время сборки

Система SHALL выбирать `js` или `rust` через `VITE_HARRIER_CORE_ENGINE`. Значение `js` MUST быть по умолчанию. Одна сборка MUST использовать только один движок.

#### Scenario: Сборка без флага

- **WHEN** разработчик собирает клиент без `VITE_HARRIER_CORE_ENGINE`
- **THEN** composition root создаёт JS-реализацию `HarrierCore`

#### Scenario: Rust dev-сборка

- **WHEN** разработчик запускает dev-сборку со значением `rust`
- **THEN** composition root создаёт Tauri-реализацию без вызовов JS-движка

#### Scenario: Rust production-сборка

- **WHEN** разработчик запускает production build со значением `rust`
- **THEN** сборка возвращает ошибку конфигурации до выпуска артефактов

### Requirement: Чистый старт Rust-сессии

Rust runtime SHALL хранить сессию отдельно от JS runtime. Он MUST NOT читать IndexedDB, ключи шифрования или session keys JS-движка.

#### Scenario: Первый запуск Rust

- **WHEN** localStorage содержит только JS-сессию, а пользователь запускает Rust runtime
- **THEN** клиент предлагает новый вход вместо восстановления JS-сессии

#### Scenario: Logout активного движка

- **WHEN** пользователь выполняет logout из Rust runtime
- **THEN** клиент удаляет только Rust session keys и сохраняет JS-сессию

### Requirement: Ошибки и секреты Rust-ядра

Rust-ядро SHALL преобразовывать ошибки SDK и HTTP в `CoreError`. Логи MUST NOT содержать access token, password или session DTO.

#### Scenario: HTTP-ошибка

- **WHEN** homeserver возвращает 401 или 429
- **THEN** ядро возвращает `unauthorized` или `rate-limited` с доступной retry metadata

#### Scenario: Логи аутентификации

- **WHEN** login или restore возвращает успех или ошибку
- **THEN** tracing не содержит access token, password и session DTO

## MODIFIED Requirements

### Requirement: Опциональные возможности движка

Ядро SHALL объявлять поддержку необязательных возможностей через capabilities. JS-реализация фазы 0 MUST сохранять текущие calls и threads. Реализация MUST объявлять `readOnly`, если она не поддерживает запись. UI MUST обрабатывать отсутствие возможности без raw-доступа к движку.

Реализация с `readOnly=true` MUST возвращать `CoreError` с кодом `unsupported` для команд записи. Она MUST NOT сообщать успех без выполнения операции. UI MUST отключать соответствующие действия записи.

#### Scenario: Calls доступны

- **WHEN** JS-адаптер объявляет calls
- **THEN** текущие call/MatrixRTC/widget сценарии используют calls-интерфейс и продолжают работать без импорта SDK в UI

#### Scenario: Calls недоступны

- **WHEN** другая реализация не объявляет calls
- **THEN** UI отключает соответствующие действия, а другие домены ядра продолжают работать

#### Scenario: Rust read-only режим

- **WHEN** composition root создаёт Rust-реализацию
- **THEN** capabilities содержат `readOnly=true`, `calls=false`, `threads=false` и `crypto=false`

#### Scenario: Отключение записи в UI

- **WHEN** пользователь открывает комнату на движке с `readOnly=true`
- **THEN** UI отключает composer, edit, reactions, uploads, typing и room-management действия

#### Scenario: Прямой вызов неподдерживаемой команды

- **WHEN** потребитель вызывает команду записи в обход UI guards
- **THEN** ядро возвращает `CoreError` с кодом `unsupported` и не выполняет write request

#### Scenario: Полные возможности JS

- **WHEN** composition root создаёт JS-реализацию
- **THEN** capabilities содержат `readOnly=false`, а текущие команды записи продолжают работать

### Requirement: Общий контрактный тест-сьют

Проект SHALL содержать независимый от реализации сьют. JS-реализация MUST проходить полный сьют через `CoreContractHarness`. Read-only профиль SHALL использовать общие JSON-документы с fixtures, operations и ожиданиями.

Rust-реализация MUST проходить read-only профиль через публичный интерфейс `harrier-core`. Оба runner MUST использовать одни документы и нормализацию JSON. Следующие фазы SHALL расширять профили без дублирования ожиданий.

#### Scenario: Прогон одной фикстуры на реализациях

- **WHEN** harness разных реализаций применяет одну фикстуру initial/incremental sync
- **THEN** snapshots после нормализации и результаты команд совпадают с общими ожиданиями

#### Scenario: Регрессия relation или unread

- **WHEN** реализация неверно обрабатывает edit/reaction/thread/receipt/push-rule фикстуру
- **THEN** общий сьют сообщает об ошибке на уровне контракта

#### Scenario: Read-only профиль на Rust

- **WHEN** Rust-runner исполняет JSON-документы read-only профиля
- **THEN** auth, rooms и timeline соответствуют тем же ожиданиям, что и JS-реализация

#### Scenario: Команда вне read-only профиля

- **WHEN** Rust-реализация получает сценарий записи из полного сьюта
- **THEN** она возвращает `unsupported`, а JS-реализация продолжает проходить исходный сценарий

#### Scenario: Интеграция с Synapse

- **WHEN** CI запускает read-only интеграцию против локального Synapse
- **THEN** Rust-ядро выполняет login, restore, rooms и timeline через публичный интерфейс
