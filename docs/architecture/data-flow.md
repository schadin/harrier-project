# Потоки данных

Этот блок описывает сквозные сценарии: как данные идут от Matrix к экрану и обратно. Другие блоки: [обзор](./README.md), [контракт ядра](./core-contract.md), [Rust-ядро](./rust-core.md), [Tauri-обёртка](./desktop-shell.md).

## 1. Запуск и выбор движка

```text
VITE_HARRIER_CORE_ENGINE (js по умолчанию)
        │
        ▼
client/src/client/runtime/index.ts
        ├── js:   createAuthOperations + createMatrixJsCoreFromSession
        └── rust: createTauriAuthOperations + createTauriCore + restoreTauriSession
        │
        ▼
CoreProvider (client/src/app/hooks/useCore.ts)
        │
        ▼
React-компоненты через useCore() и хуки
```

- `js` использует `matrix-js-sdk` внутри `core-matrix-js`.
- `rust` использует Tauri IPC и ядро `harrier-core`.
- `rust` разрешён только в dev-сборке. Плагин `harrier-core-engine-guard` в `vite.config.js` запрещает его в production.
- Один движок работает на одну сборку.

## 2. Вход и восстановление сессии

```mermaid
sequenceDiagram
  participant UI as Экран входа
  participant CORE as HarrierCore.auth
  participant SDK as matrix-js-sdk или IPC
  participant HS as Homeserver
  UI->>CORE: discover(baseUrl)
  CORE->>HS: /.well-known/matrix/client + versions
  HS-->>CORE: адреса и версии
  UI->>CORE: loginFlows()
  UI->>CORE: login(identifier, password)
  CORE->>HS: POST /login
  HS-->>CORE: accessToken, userId, deviceId
  CORE-->>UI: SessionView
  UI->>CORE: start()
```

- JS-ветка хранит сессию в IndexedDB и ключах `cinny_*`.
- Rust-ветка хранит сессию в ключах `harrier_rust_*`.
- Первый запуск Rust требует нового входа.
- `restore` восстанавливает сессию из сохранённых данных.
- Logout удаляет ключи только активного движка.
- Пароль и токен не логируются.

## 3. Синхронизация

### JS-движок

```mermaid
sequenceDiagram
  participant HS as Homeserver
  participant SDK as MatrixClient
  participant AD as core-matrix-js
  participant ST as SnapshotStore
  participant UI as React
  HS-->>SDK: sync / события
  SDK-->>AD: RoomEvent, Sync, Decrypted
  AD->>AD: пересчёт view-моделей
  AD->>ST: publish(revision + 1, value)
  ST-->>UI: слушатель получает снимок
```

### Rust-движок

```mermaid
sequenceDiagram
  participant HS as Homeserver
  participant RC as harrier-core
  participant IPC as src-tauri (Channel)
  participant TA as core-tauri
  participant UI as React
  HS-->>RC: sliding sync
  RC->>RC: RoomListWatcher, Timelines
  RC-->>IPC: Snapshot(revision, value)
  IPC-->>TA: ChannelSnapshot
  TA->>TA: RemoteSnapshotStore
  TA-->>UI: подписка useSyncExternalStore
```

- В обоих случаях UI получает неизменяемый снимок с монотонной ревизией.
- Слушатель сначала получает текущий снимок, затем только новые ревизии.
- Tauri-канал открывает первую подписка. Последняя подписка закрывает канал.
- Rust sync работает только на sliding sync. Без него ядро возвращает `Unsupported`.

## 4. Комнаты

```text
Список комнат:
  Matrix state ──> RoomSummaryView[] ──> rooms.all / rooms.list
  Matrix state ──> UnreadCountView   ──> rooms.unreads

Детали комнаты:
  roomId + Matrix state ──> RoomView ──> rooms.room(roomId)
                           ├─ участники
                           ├─ power levels
                           ├─ алиасы, шифрование, тема
                           └─ space children
```

- JS-адаптер подписывается на события комнат и состояния.
- Rust-ядро держит `RoomViews` и обновляет открытые `RoomView`.
- Счётчик непрочитанного в Rust хранит последнее ненулевое значение: SDK сбрасывает его при пропуске sync.
- Сортировку и агрегацию непрочитанного на JS-стороне помогают делать `factoryRoomIdSort`, `putUnreadInfo`, `unreadEqual`.

## 5. Таймлайн и история

```mermaid
sequenceDiagram
  participant UI as Лента
  participant TL as timeline module
  participant SDK as Движок
  UI->>TL: timeline(roomId)
  TL-->>UI: TimelineView (initial snapshot)
  SDK-->>TL: live events
  TL-->>UI: новая ревизия
  UI->>TL: paginateBackward(roomId)
  TL-->>UI: страница истории и новый токен
```

- JS-адаптер переводит SDK-события в `TimelineItem`.
- Rust-ядро проецирует `matrix_sdk_ui::Timeline` и читает историю через `/messages`.
- Rust-пакет на 10 000 событий даёт не больше двух ревизий.
- `release_timeline` освобождает таймлайн после закрытия канала.
- Метки прочтения приходят из read receipts. Ядро не отправляет команды записи.

## 6. Отправка сообщения

```text
JS:
  Редактор ──> HarrierCore.send ──> MatrixClient.send ──> Homeserver
              └─> SendStatusView: sending / sent / failed
              └─> повторная отправка и локальное удаление

Rust (сейчас):
  Редактор ──> core-tauri ──> core_send_message ──> CoreError::Unsupported
```

- JS-движок поддерживает отправку, реакции и правки.
- Rust-ядро объявлено read-only. Команды записи возвращают `Unsupported`, а не фиктивный успех.
- UI получает capabilities и скрывает или блокирует недоступные действия.
- Ошибка отправки показывает toast и причину.

## 7. Прочтения и непрочитанное

- События read receipts приходят из Matrix.
- В клиенте атом `roomToUnread` агрегирует счётчики.
- `recomputeRoom` — единственная точка пересчёта.
- Маркеры прочтения имеют режимы `avatars`, `status`, `checkmark`, `off`.
- В Rust-ядре счётчик хранит последнее ненулевое значение.
- Команда `mark_read` в Rust пока возвращает `Unsupported`.

## 8. Присутствие и статус

```mermaid
sequenceDiagram
  participant UI as Меню статуса
  participant P as presence module
  participant HS as Homeserver
  participant R as Комнаты
  UI->>P: setStatus(emoji, text)
  P->>HS: status_msg через presence
  HS-->>P: подтверждение
  P-->>R: m.notice в statusNoticeRoomId
  Note over P,HS: после перезапуска клиент явно запрашивает presence
```

- Статус = emoji + текст до 60 символов.
- После перезапуска клиент запрашивает presence явно.
- Приоритет у сервера. Клиент не навязывает `online`.
- Пресеты бывают стандартные и пользовательские.
- Для уведомления о смене статуса используется `m.notice`.

## 9. Уведомления

```text
Live-событие при SYNCING
  └─> комната не Mute?
        └─> E2EE?
              ├─ да: ждать Decrypted, таймер 5 с
              └─ нет: показать сразу
  └─> tag = roomId (дедупликация)
  └─> превью: extractMessagePreview (100 символов)
  └─> Tauri notification plugin или Web API
```

- Уведомления получают только live-события.
- Приглашения в комнаты уведомляются отдельно.
- Для зашифрованных сообщений превью строится после расшифровки.
- Медиа, удалённые сообщения и emote имеют свои типы превью.

## 10. Черновики и локальное состояние

- Черновик сообщения сохраняется в localStorage по ключу с `roomId`.
- После перезапуска черновик восстанавливается.
- Состояние настроек клиента хранит `settings.ts`.
- Single-instance хранит JSON-файл в `app_data_dir`.
- Позицию и размер окна хранит `tauri-plugin-window-state`.

## Инварианты потоков

1. Данные движка не мутируют. Каждое изменение даёт новый снимок.
2. Ревизия монотонна. Устаревший снимок отбрасывается.
3. Один `roomId` имеет одно хранилище таймлайна.
4. UI не видит SDK-объекты.
5. Секреты не попадают в логи, снимки и IPC-сообщения.
6. Read-only операции Rust отвечают `Unsupported`, а не пустым успехом.
7. Источник данных чата — Matrix. Локальные слои хранят только кеш, черновики и настройки.
