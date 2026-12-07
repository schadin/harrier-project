# React-клиент

Клиент лежит в `desktop/client`. Это форк веб-клиента Cinny на React 18, TypeScript и Vite 5. Он работает в браузере и внутри Tauri. Другие блоки: [обзор](./README.md), [контракт ядра](./core-contract.md), [потоки данных](./data-flow.md), [Tauri-обёртка](./desktop-shell.md).

## Точки входа

```text
index.html (#root, #portalContainer)
  └─> src/index.tsx
        ├─ шрифт Inter, стили folds, src/index.css
        ├─ enableMapSet() (immer)
        ├─ ./app/i18n
        ├─ регистрация service worker
        └─ createRoot(<App />)

src/app/pages/App.tsx
  └─ провайдеры:
     Tooltip → PopOut → Overlay → ScreenSize → FeatureCheck
     → ClientConfigLoader → ClientConfigProvider
     → QueryClientProvider → JotaiProvider
     → RouterProvider + SendErrorToast
```

- `FeatureCheck` проверяет поддержку IndexedDB.
- `ClientConfigLoader` загружает `config.json` через `fetch`.
- Роутер создаёт `createRouter(clientConfig, screenSize)`. Смена размера экрана пересоздаёт его.
- `vite.config.js` задаёт порт 8080 и подставляет `__CINNY_VERSION__`.
- Плагин `coreEngineGuard` запрещает Rust-движок в production.
- `VitePWA` собирает service worker из `src/sw.ts`.

## Слои каталогов

| Каталог | Роль | Примеры |
|---------|------|---------|
| `src/app/components` | Переиспользуемые UI-блоки на дизайн-системе `folds` | `Modal500`, `page/Page`, `nav/`, `editor/`, `message/`, `media/` |
| `src/app/features` | Вертикальные функциональные срезы | `room/`, `settings/`, `lobby/`, `search/`, `ds-task-bot/`, `call/` |
| `src/app/pages` | Маршрутные экраны и композиция | `App.tsx`, `Router.tsx`, `auth/`, `client/` |
| `src/app/hooks` | Связь React с ядром и DOM | `useCore`, `useCoreRoom`, `useCoreTimeline`, `useSpaceHierarchy`, `useScreenSize` |
| `src/app/state` | Состояние jotai | `settings.ts`, `room-list/`, `room/roomToUnread.ts`, `spaceSort.ts` |
| `src/app/plugins` | Не-UI модули-помощники | `markdown/`, `text-area/`, `call/`, `custom-emoji/`, `react-prism/` |
| `src/app/utils` | Чистые помощники и адаптеры ядра | `coreRoomActions.ts`, `notification.ts`, `sanitize.ts`, `desktop.ts` |
| `src/app/styles` | Глобальные стили vanilla-extract | `Modal.css.ts`, `Text.css.ts`, `CustomHtml.css.ts` |
| `src/client` | Граница с движком Matrix | `initMatrix.ts`, `runtime/` |
| `src/types` | DTO и типы протокола | `matrix/room.ts`, `matrix/accountData.ts`, `matrix/protocol.ts` |
| `src/util` | Унаследованные JS-помощники | `colorMXID.js`, `cryptE2ERoomKeys.js` |

- `src/app/plugins` не является реестром расширений. Это набор библиотечных модулей.
- Самый внешний модуль — `plugins/call/`: Element Call в iframe через `matrix-widget-api`.
- Расширяемость обеспечивает контракт ядра, а не реестр плагинов.

## Маршрутизация

- Маршруты объявлены в `src/app/pages/Router.tsx`.
- Константы путей лежат в `src/app/pages/paths.ts`.
- Построители ссылок лежат в `src/app/pages/pathUtils.ts`.
- `config.json` включает `createHashRouter`. Иначе работает `createBrowserRouter` с `basename` из `BASE_URL`.

| Ветка | Путь | Содержимое |
|-------|------|------------|
| Индекс | `/` | Redirect на `/home/` или `/login/` |
| Авторизация | `/login/:server?`, `/register/:server?`, `/reset-password/:server?` | `AuthLayout` |
| Клиент | `/home/`, `/direct/`, `/:spaceIdOrAlias/`, `/explore/`, `/create`, `/inbox/` | Защищённая часть |
| 404 | `/*` | «Page not found» |

- Загрузчик защищённой ветки читает `runtime.sessionStore.read()`.
- Вложенные экраны: комнаты, лобби, поиск, уведомления, приглашения.
- Настройки, поиск и создание комнат живут в модальных состояниях jotai, а не в маршрутах.
- Модальные рендереры смонтированы в дереве защищённой ветки.
- На мобильном навигация скрывается при открытом вложенном экране.

## Состояние

```mermaid
flowchart LR
  CORE["SnapshotStore ядра"] -->|useSyncExternalStore| BIND["useBindAtoms"]
  BIND --> A1["allRoomsAtom"]
  BIND --> A2["roomToUnreadAtom"]
  BIND --> A3["roomToParentsAtom"]
  BIND --> A4["spaceSortAtom"]
  A1 --> UI["Компоненты React"]
  A2 --> UI
  A3 --> UI
  A4 --> UI
  SET["settingsAtom (localStorage)"] --> UI
  Q["TanStack Query"] --> UI
```

- Jotai хранит UI-состояние: настройки, модальные окна, производные выборки.
- `useBindAtoms` подписывает шесть атомов на снимки ядра: DM, приглашения, комнаты, иерархию пространств, непрочитанное, сортировку.
- `settingsAtom` пишет настройки в localStorage по ключу `settings`. `useSetting` даёт значение и сеттер.
- Per-user атомы создают `atomFamily` и `atomWithLocalStorage`.
- TanStack Query отвечает только за запрос-ответ. Он используется в четырёх местах: сводка комнаты, иерархия пространства, поиск сообщений, публичные комнаты сервера.
- Сессия хранится в `src/client/runtime/sessionStore.ts`. Ключи `cinny_*` и `harrier_rust_*` не пересекаются.
- Аккаунт один. Мультиаккаунт закомментирован.

## Связь с Matrix

```text
src/client/runtime/index.ts
  ├─ resolveCoreEngine(VITE_HARRIER_CORE_ENGINE, PROD)
  ├─ js:   createAuthOperations + createMatrixJsCoreFromSession
  └─ rust: createTauriAuthOperations + restoreTauriSession + createTauriCore
        │
        ▼
ClientRoot.tsx: runtime.initClient(session)
        │         core.auth.start()
        │         core.crypto.refreshDevices()
        ▼
CoreProvider / useCore()
```

- Прямых импортов `matrix-js-sdk` в `src/` нет.
- SDK живёт только в `packages/core-matrix-js`.
- `matrix-widget-api` остаётся только в `src/app/plugins/call/`.
- Tauri-вызовы сосредоточены в `runtime/transport.ts`, `utils/desktop.ts`, `utils/notification.ts` и `hooks/useFilePasteHandler.ts`.
- `ClientRoot` показывает интерфейс после фазы sync `prepared`.
- Границу проверяют ESLint, `scripts/check-core-boundary.mjs` и тесты `*.boundary.test.ts`.

## Оформление

- `@vanilla-extract/vite-plugin` собирает 72 файла `*.css.ts` рядом с компонентами.
- Дизайн-система `folds` даёт компоненты и токены `color` и `config`.
- `src/colors.css.ts` объявляет темы `createTheme`: silver, dark, butter, dracula, alucard.
- Dracula: фон `#282A36`, основной цвет `#BD93F9`.
- Alucard: фон `#FFFBEB`, основной цвет `#644AC9`.
- `ThemeManager.tsx` применяет классы тем к `document.body`.
- Поддерживается монохромный режим через CSS `grayscale(1)`.
- Неавторизованные экраны следуют `prefers-color-scheme`.
- Брендинг Harrier закоммичен в исходники: `index.html`, `manifest.json`, `tauri.conf.json`, SVG-логотипы.
- Константа `__CINNY_VERSION__` осталась исторической.

## i18n

- `src/app/i18n.ts` инициализирует i18next с HTTP-backend и детектором языка.
- Язык по умолчанию — `en`. Загрузка идёт по коду языка.
- Переводы лежат в `public/locales/en.json`, `ru.json`, `de.json`.
- Покрытие мало: файлы занимают 3–7 КБ и покрывают DsTaskBot, палитру и отдельные сообщения.
- `useTranslation` используют около восьми файлов.
- Большая часть строк пока английские литералы.

## Service worker

- `src/sw.ts` хранит сессию каждой вкладки.
- Он подставляет `Authorization: Bearer` для загрузки медиа Matrix.
- `src/sw-session.ts` отправляет сессию в активный worker.
- При logout сессия сбрасывается.

## Тесты

- Раннер: Vitest, `npm test` → `vitest run`.
- Отдельного `vitest.config.*` нет. Окружение по умолчанию — Node.
- Компонентные тесты рендерят HTML через `react-dom/server`.
- Около 130 файлов `*.test.ts(x)`: 90 в `src/`, 40 в `packages/`.
- Категории:
  - границы ядра и SDK (`*.boundary.test.ts`);
  - среда выполнения (`engine.test.ts`, `sessionStore.test.ts`);
  - режим только чтения (`readOnly*.test.tsx`);
  - состояние и хуки;
  - модели и парсеры.
- Контрактный сьют запускают командой `npx vitest run packages`.
- `npm run lint` объединяет ESLint, Prettier и проверку границы.
- `npm run typecheck` запускает `tsc --noEmit`.

## Выводы

1. UI не зависит от `matrix-js-sdk`. Контракт отдаёт plain-data views, снимки и `CoreResult`.
2. Один корень композиции обслуживает два движка. Production запрещает Rust.
3. Jotai хранит UI-состояние, а снимки ядра дают данные. TanStack Query нужен точечно.
4. Сессия привязана к движку и лежит в localStorage.
5. Маршруты централизованы, а модальные окна живут в состоянии.
6. Оформление построено на vanilla-extract и `folds`. Тем шесть, включая Dracula и Alucard.
7. Tauri-интеграция изолирована. Веб-сборка работает без неё.
8. i18n подключён, но покрытие мало.
9. Тесты проверяют логику и границы, а не DOM.
