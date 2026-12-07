# Сборка и доставка

Этот блок описывает путь от исходников к артефактам и связь версий в манифестах. Другие блоки: [обзор](./README.md), [Tauri-обёртка](./desktop-shell.md), [контракт ядра](./core-contract.md).

## Два режима запуска

| Режим | Команда | Что происходит |
|-------|---------|----------------|
| Dev | `npm run tauri dev` | Tauri открывает `http://localhost:8080`, работает Vite с HMR |
| Release | `npm run tauri build` | Tauri раздаёт статику `client/dist` через `tauri-plugin-localhost` на порту 44548 |

- Dev-команда запускает Vite через `beforeDevCommand`: `cd client && npm start`.
- Release-команда сначала собирает фронтенд: `cd client && npm run build`.
- `src-tauri/src/lib.rs` выбирает режим: в debug окно открывает `devUrl`, в release — внешний адрес `http://localhost:44548`.
- `NO_PROXY`/`no_proxy` получают `localhost,127.0.0.1`, иначе окружение может перехватить запросы.
- Capability `src-tauri/capabilities/migrated.json` разрешает доступ к `http://localhost:44548`.

## Версии

Источник правды для десктопа — `desktop/package.json`. Скрипт `scripts/update-version.mjs` синхронизирует версию по всем манифестам.

```text
desktop/package.json ─┬─> package-lock.json
                      ├─> src-tauri/Cargo.toml ─> Cargo.lock
                      └─> src-tauri/tauri.conf.json (version + wix.version)
```

- `npm run bump <version>` в `desktop/` запускает `update-version.mjs`.
- WiX не принимает pre-release. Скрипт переносит номер сборки в четвёртое поле: `4.12.6-harrier.9-beta` → `4.12.6.9`.
- Версия `client/package.json` живёт отдельно. Её обновляет `client/scripts/update-version.js`.
- Клиент подставляет свою версию в UI через `__CINNY_VERSION__`.
- Версию меняет только пользователь явной командой. Это правило есть в `AGENTS.md` и `docs/RELEASING.md`.

## CI

Workflow лежат в `desktop/.github/workflows/`.

| Workflow | Триггер | Назначение |
|----------|---------|------------|
| `test.yml` | pull request, ручной запуск | Проверки и пробная сборка |
| `tauri.yml` | `release: published` | Сборка и загрузка артефактов в релиз |
| `archive.yml` | `release: published` | Zip исходников монорепо |
| `pr-title.yml` | pull request | Semantic-проверка заголовка |

`test.yml` выполняет:

1. Тесты интеграции `harrier-core` с Synapse на порту 8008.
2. `lint`, `typecheck` и `test` клиента.
3. Сборку клиента с `VITE_HARRIER_CORE_ENGINE=js`.
4. `check:core-types` — сверку типов из Rust с файлами в репозитории.
5. `cargo test --workspace` и контрактные тесты.
6. Пробную `tauri-action` без публикации.

## Артефакты релиза

`tauri.conf.json` задаёт `bundle.targets: "all"`. Релиз содержит шесть файлов.

| Артефакт | Платформа | Источник |
|----------|-----------|----------|
| `Harrier_desktop-x86_64.msi` | Windows | WiX-бандлер |
| `Harrier_desktop-x86_64.deb` | Linux | deb-бандлер |
| `Harrier_desktop-x86_64.AppImage` | Linux | AppImage-бандлер |
| `Harrier_desktop-universal.dmg` | macOS | DMG-бандлер |
| `Harrier_desktop-universal.app.tar.gz` | macOS | Архив `.app` |
| `harrier-desktop-<tag>.zip` | любая | `archive.yml` |

- MSI использует кастомизацию из `src-tauri/wix/`.
- Подписи нет: `certificateThumbprint` и `signingIdentity` пустые.
- Linux-сборка требует `libwebkit2gtk-4.1-dev`, `libappindicator3-dev`, `librsvg2-dev`, `patchelf`.

## Процесс выпуска

Полный процесс — в [RELEASING.md](../RELEASING.md). Кратко:

1. Собрать release notes по коммитам и issues.
2. Пройти чек-лист: закрытые задачи, чистые `lint` и `typecheck`, версию подняли по команде.
3. Сделать тег `v<version>` и запушить ветку и тег.
4. Создать релиз через `gh release create`; для предрелиза указать `--prerelease`.
5. Дождаться трёх job'ов `tauri.yml` и `archive.yml`.
6. Проверить шесть файлов в релизе.

- Задачу в release notes указывают полной ссылкой: `[#50](https://github.com/schadin/harrier-project/issues/50)`.
- Короткий `#50` недопустим: GitHub откроет issues репозитория публикации, а их там нет.
- Тег после публикации не переиспользуют. Откат удаляет релиз и тег, откатывает bump-коммит и требует новый номер версии.

## Веб-legacy

- Репозиторий `schadin/harrier` отдельный. Локальной копии в этом workspace нет.
- Сайт выходит на GitHub Pages: <https://schadin.github.io/harrier/>.
- Версия веба независима от десктопа.
- Веб обновляют отдельным релизом только при критических исправлениях.

## Сборка: главные выводы

1. Dev и release имеют одно отличие: источник фронтенда — Vite или localhost-плагин.
2. Одна команда `bump` синхронизирует npm, Cargo и Tauri.
3. CI проверяет границу ядра и совпадение типов из Rust с файлами в репозитории.
4. Публикацию запускает создание релиза, а не push тега.
5. Веб-legacy живёт отдельно и не входит в чек-лист десктоп-релиза.
