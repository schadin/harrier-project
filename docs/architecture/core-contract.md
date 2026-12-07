# Контракт ядра `@harrier/core`

Контракт отделяет React-клиент от движка Matrix. UI видит view-модели, команды и снимки. Он не видит `MatrixClient`, `Room` или `MatrixEvent`. Другие блоки: [обзор](./README.md), [React-клиент](./react-client.md), [Rust-ядро](./rust-core.md), [Tauri-обёртка](./desktop-shell.md), [потоки данных](./data-flow.md).

## Пакеты

```mermaid
flowchart TD
  CORE["@harrier/core<br/>контракт"]
  JS["@harrier/core-matrix-js<br/>полная JS-реализация"]
  TAURI["@harrier/core-tauri<br/>read-only IPC-реализация"]
  TESTS["@harrier/core-contract-tests<br/>сьют и профили"]
  REACT["React-клиент"]

  JS --> CORE
  TAURI --> CORE
  TESTS --> CORE
  JS --> TESTS
  REACT --> CORE
```

| Пакет | Роль | Зависит от |
|-------|------|------------|
| `core` | Чистый контракт и общие DTO | Никого |
| `core-matrix-js` | Реализация поверх `matrix-js-sdk` | `core`, SDK |
| `core-tauri` | Реализация поверх Tauri IPC, read-only | `core`, `@tauri-apps/api` |
| `core-contract-tests` | Общий сьют, harness и JSON-профили | `core` |

Клиент подключает пакеты как npm-workspaces.

## Контракт `core`

| Файл | Содержимое |
|------|------------|
| `src/core.ts` | `HarrierCore`, модули доменов, `CoreResult` |
| `src/snapshot.ts` | `Snapshot<T>`, `SnapshotStore<T>`, `WritableSnapshotStore<T>`, `createSnapshotStore` |
| `src/views.ts` | Plain view-модели: комнаты, таймлайн, участники, устройства, присутствие |
| `src/error.ts` | Класс `CoreError` и `CoreErrorCode` |
| `src/permissions.ts` | Power levels и права комнаты |
| `src/members.ts` | Сортировка и поиск участников |
| `src/roomList.ts` | Сортировка комнат и агрегация непрочитанного |
| `src/generated/core.ts` | DTO из Rust, файл не правят вручную |

`HarrierCore` содержит модули `auth`, `rooms`, `timeline`, `presence`, `crypto`, `notifications`, `media`, `send`, `uploads` и опциональные `calls`.

Основные типы:

- `Snapshot<T>` = `{ revision: number, value: T }`.
- `CoreResult<T>` = `{ ok: true, value }` или `{ ok: false, error: CoreError }`.
- `CoreCapabilities` = `{ calls, threads, crypto, readOnly }`.
- `CoreError` хранит `code`, `retryable`, `httpStatus`, `errcode`, `data`, `retryAfterMs`.

React получает ядро через `CoreProvider` и `useCore()`. Типовые хуки: `useCoreRoom`, `useCoreRoomMeta`, `useCoreTimeline`, `useUserPresence`, `useDeviceList`.

## Адаптер `core-matrix-js`

Это единственное место с прямыми импортами `matrix-js-sdk` и `matrix-widget-api`.

```text
matrix-js-sdk события
        │
        ▼
createMatrixJsCore (core.ts)
        │  toSummary / buildRoomView / buildItem
        ▼
WritableSnapshotStore.publish
        │
        ▼
React (useSyncExternalStore)
```

- Публичный API адаптера: `createMatrixJsCoreFromSession`, `createAuthOperations`, `MatrixJsSession`, `MatrixJsCoreOptions`.
- `session.ts` создаёт `IndexedDBStore`, `IndexedDBCryptoStore` и `MatrixClient`, затем запускает `initRustCrypto()`.
- `core.ts` собирает все модули и подписки на события SDK.
- `error.ts` переводит HTTP-статус и SDK-ошибку в `CoreError`.
- `eventView.ts`, `plain.ts` убирают SDK-объекты из данных.
- `secretStorageKeys.ts` обслуживает Secret Storage.
- `call/` реализует MatrixRTC и виджет звонков.
- Возможности адаптера: `calls: true`, `threads: true`, `readOnly: false`.

## Адаптер `core-tauri`

Адаптер работает поверх IPC и покрывает read-only профиль.

| Файл | Роль |
|------|------|
| `transport.ts` | 14 команд `core_*` и 4 канала |
| `snapshot.ts` | `RemoteSnapshotStore` с одной ленивой IPC-подпиской |
| `auth.ts` | Discovery, вход и restore через IPC |
| `core.ts` | `TauriCore`: реальные снимки sync, комнат и таймлайна |
| `error.ts`, `result.ts` | Разбор `CoreErrorDto` и обёртка `invokeCore` |
| `generated/commands.ts` | Привязки команд из Rust, только для проверки |

- `createRemoteSnapshotStore` принимает только растущие ревизии.
- Последний локальный слушатель закрывает IPC-подписку.
- `TauriCore` объявляет `readOnly: true`, `calls: false`, `threads: false`, `crypto: false`.
- Остальные операции возвращают `unsupported` или безопасный пустой снимок.
- Реальные подписки: sync, список комнат, комната, таймлайн, пагинация назад.

## Контрактные тесты

`core-contract-tests` содержит общий сьют и декларативные профили.

- `suite.ts` предоставляет `contractTest` и `runCoreContractSuite`.
- `cases/*.ts` описывают сценарии по доменам: auth, rooms, timeline, send, crypto, media, presence, notifications, calls и другим.
- `harness.ts` задаёт абстрактный harness. Тесты работают только через публичный API.
- `profiles/read-only/v1/*.json` содержат `fixture`, `transport`, `operations` и `snapshots`.
- JS-адаптер исполняет сьют в `core-matrix-js/src/testing/contract.test.ts`.
- Rust-ядро исполняет те же JSON-профили в `desktop/core/tests/contract/`.
- Команда запуска: `cd desktop/client && npx vitest run packages`.

## Типы из Rust

```text
harrier-core DTO ──specta──> client/packages/core/src/generated/core.ts
src-tauri команды ──tauri-specta──> client/packages/core-tauri/src/generated/commands.ts
```

- `npm run generate:core-types` запускает оба генератора.
- `npm run check:core-types` генерирует файлы во временный каталог и сравнивает побайтово.
- CI выполняет проверку в `test.yml`.
- `specta_export.rs`, `check_core_types.rs` и `bindings.rs` дополнительно следят за стабильностью.
- Generated-файлы не правят вручную. Источник истины — Rust.

## Границы и инварианты

- `matrix-js-sdk` разрешён только в `core-matrix-js`.
- `core` не импортирует Tauri, React, SDK и widget API.
- `core-tauri` не импортирует SDK и `core-matrix-js`.
- Границу проверяют четыре механизма:
  1. ESLint `no-restricted-imports`.
  2. AST-скрипт `check-core-boundary.mjs`.
  3. Тесты `dependencies.test.ts` и `boundary.test.ts`.
  4. CI.
- Снимки заморожены через `Object.freeze`. Старый снимок не меняется после публикации.
- `createSnapshotStore` переиспользует неизменённые подобъекты (structural sharing).
- Ревизия растёт только при изменении значения.
- Все отказы приходят как `CoreError`, а не как SDK-исключение.
- Путь `js` работает по умолчанию. `rust` разрешён только в dev-сборке. Production-сборка с `rust` падает с ошибкой конфигурации.

## Выводы

1. `@harrier/core` не имеет зависимостей и задаёт общий язык UI и движка.
2. Две реализации контракта используют разные движки, но один набор типов.
3. `SnapshotStore` с ревизией и structural sharing — единый шов между движком и React.
4. `CoreResult` и `CoreError` заменяют SDK-исключения нормализованным результатом.
5. Общий сьют и JSON-профили проверяют обе реализации одинаковыми сценариями.
6. Типы выводятся из Rust, а CI ловит расхождение.
7. Границу импортов защищают четыре независимых механизма.
