# Архитектура Harrier

Этот каталог описывает архитектуру проекта Harrier: десктопного и веб-клиента для протокола Matrix. Документы разбиты на небольшие блоки. Каждый блок можно читать отдельно, ссылки ведут к соседним темам.

## Главная схема

```mermaid
flowchart TB
  subgraph Desktop["Harrier Desktop (Tauri v2)"]
    UI["React-клиент<br/>client/src/app"]
    Contract["@harrier/core<br/>контракт"]
    JSA["@harrier/core-matrix-js"]
    TAA["@harrier/core-tauri"]
    Shell["Tauri-обёртка<br/>src-tauri (Rust)"]
    Core["harrier-core<br/>desktop/core (Rust)"]
  end

  SDKJS["matrix-js-sdk"]
  SDKRS["matrix-sdk / matrix-sdk-ui"]
  HS[("Matrix homeserver")]
  OS["ОС: трей, уведомления,<br/>буфер обмена, окно"]

  subgraph WebLegacy["Harrier Web-legacy (schadin/harrier)"]
    Web["React + Vite"]
    Pages["GitHub Pages"]
  end

  UI --> Contract
  Contract --> JSA
  Contract --> TAA
  JSA --> SDKJS
  TAA -->|"IPC: invoke + Channel"| Shell
  Shell --> Core
  Core --> SDKRS
  SDKJS --> HS
  SDKRS --> HS
  Shell --> OS
  Web --> SDKJS
  Web --> Pages
```

Схема показывает главное:

- React-клиент не говорит с Matrix напрямую. Он работает через контракт `@harrier/core`.
- Контракт имеет два адаптера: JS и Tauri.
- JS-адаптер использует `matrix-js-sdk`.
- Tauri-адаптер идёт через IPC в Rust-обёртку и ядро `harrier-core` на `matrix-sdk`.
- Веб-legacy работает с Matrix напрямую через `matrix-js-sdk` и живёт отдельно.

## Как читать набор

### Система целиком

| Документ | О чём |
|----------|-------|
| [context.md](./context.md) | Внешние системы, репозитории, акторы, способы поставки |
| [decisions.md](./decisions.md) | Инварианты и ключевые архитектурные решения |

### Слои десктопа

| Документ | О чём |
|----------|-------|
| [react-client.md](./react-client.md) | React-клиент: каталоги, маршруты, состояние, оформление |
| [core-contract.md](./core-contract.md) | Пакеты контракта и адаптеры `core-matrix-js`, `core-tauri` |
| [rust-core.md](./rust-core.md) | Крейт `harrier-core`: сессия, sync, комнаты, таймлайн |
| [desktop-shell.md](./desktop-shell.md) | Tauri-обёртка: окно, трей, IPC, capabilities |

### Данные и домены

| Документ | О чём |
|----------|-------|
| [data-flow.md](./data-flow.md) | Сквозные потоки: вход, sync, отправка, прочтения, presence |
| [domains.md](./domains.md) | Доменная модель OpenSpec и связь доменов с кодом |

### Процессы

| Документ | О чём |
|----------|-------|
| [build-and-delivery.md](./build-and-delivery.md) | Dev и release, версии, CI, артефакты, выпуск |

## Три слоя десктопа

```text
┌──────────────────────────────────────────────────────┐
│ React-клиент (client/src/app)                        │
│   страницы, компоненты, фичи, состояние               │
├──────────────────────────────────────────────────────┤
│ Контракт @harrier/core + адаптеры                    │
│   core ──> core-matrix-js (matrix-js-sdk)             │
│        └─> core-tauri ──IPC──> src-tauri              │
├──────────────────────────────────────────────────────┤
│ Rust: Tauri-обёртка (src-tauri) + ядро (core)         │
│   окно, трей, команды, каналы ──> harrier-core        │
└──────────────────────────────────────────────────────┘
```

## Кратко о принципах

- **Один протокол.** Клиент использует только механизмы Matrix. См. [decisions.md](./decisions.md).
- **Один контракт.** UI не импортирует `matrix-js-sdk` напрямую. Границу проверяет lint.
- **Два движка.** JS работает в релизах, Rust пока read-only. Сборка выбирает движок переменной `VITE_HARRIER_CORE_ENGINE`.
- **Снимки вместо мутаций.** Состояние приходит подписками на immutable snapshots с ревизией.
- **Спеки как источник договорённостей.** Домены живут в `openspec/specs/`, изменения идут через propose → apply → archive.
- **Версию меняет только пользователь.** Push и коммит тоже ждут подтверждения.

## Границы документации

- Документы описывают текущее состояние кода в этом workspace.
- О веб-legacy здесь только обзор: его репозитория нет.
- Активные изменения имеют отдельную пометку. Их поведение может ещё не быть в коде.
- Исходные требования живут в `openspec/specs/`. Эти документы объясняют архитектуру, а не заменяют спецификации.
