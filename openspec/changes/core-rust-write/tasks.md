# Tasks: Запись на Rust-ядре (фаза 2 эпика #59)

## 1. Предусловия и baseline

- [ ] 1.1 Подтвердите порядок changes: граница представления и сужение API до расширения контракта
- [ ] 1.2 Зафиксируйте baseline `npm test`, typecheck, lint, client build и `cargo test` в issue #63
- [ ] 1.3 Проверьте thread API в `matrix-sdk-ui` 0.20.0. Запишите результат в issue #63
- [ ] 1.4 Добавьте `CoreWriteSurface` и `writeSurfaces` в `@harrier/core`. Оставьте `readOnly` производным полем
- [ ] 1.5 Добавьте failing tests capabilities для JS и Rust. Проверьте согласованность `readOnly` и списка

## 2. DTO и генерация типов

- [ ] 2.1 Добавьте failing serde tests для DTO записи, статусов отправки и загрузки
- [ ] 2.2 Реализуйте DTO в `core/src/views.rs`. Сохраните camelCase и optional поля контракта
- [ ] 2.3 Экспортируйте типы через `specta` в `client/packages/core/src/generated/`
- [ ] 2.4 Проверьте `generate:core-types` и `check:core-types` без ручных правок

## 3. Отправка и статусы

- [ ] 3.1 Добавьте failing tests отправки, local echo и статуса через mock transport
- [ ] 3.2 Реализуйте `sendMessage` и `sendEvent` через `matrix-sdk-ui::Timeline`
- [ ] 3.3 Генерируйте transaction ID. Возвращайте его как `localId`. Публикуйте `SendStatusView`
- [ ] 3.4 Реализуйте сопоставление remote echo с локальным элементом по transaction ID
- [ ] 3.5 Реализуйте очередь отправки с backoff и учётом `retryAfterMs`. Проверьте сохранение порядка
- [ ] 3.6 Реализуйте идемпотентные `cancel` и `resend`
- [ ] 3.7 Реализуйте edit и reaction. Проверьте обновление целевого элемента без дубликата
- [ ] 3.8 Реализуйте redaction. Проверьте переход в redacted и сохранение `eventId`
- [ ] 3.9 Реализуйте reply и thread reply. Проверьте связи в `TimelineItem`
- [ ] 3.10 Добавьте tests ошибок 401, 429 и обрыва сети. Проверьте retry metadata и отсутствие остановки sync

## 4. Медиа и загрузки

- [ ] 4.1 Добавьте failing tests прогресса, отмены и ошибки загрузки
- [ ] 4.2 Реализуйте приём бинарных данных через raw IPC Tauri. Не используйте JSON и base64
- [ ] 4.3 Реализуйте фоновую загрузку через `matrix-sdk` media. Публикуйте loaded, total и mxc
- [ ] 4.4 Реализуйте отмену загрузки по `localId`. Проверьте остановку задачи
- [ ] 4.5 Реализуйте скачивание файла и миниатюры. Возвращайте байты и content type
- [ ] 4.6 Реализуйте URL preview. Проверьте DTO и ошибку сети
- [ ] 4.7 Добавьте кеш миниатюр с ограничением размера. Проверьте вытеснение
- [ ] 4.8 Добавьте tests медиа с аутентификацией

## 5. Typing, presence и метки прочтения

- [ ] 5.1 Добавьте failing tests typing, presence и receipt
- [ ] 5.2 Реализуйте `setTyping` с throttle и авто-сбросом
- [ ] 5.3 Реализуйте `setOwnPresence` и обновление статуса пользователя
- [ ] 5.4 Реализуйте `markRead` для обычного и приватного receipt
- [ ] 5.5 Проверьте ошибки и отсутствие лишних сетевых запросов

## 6. Threads

- [ ] 6.1 Добавьте failing tests чтения и отправки в thread
- [ ] 6.2 Реализуйте thread timeline и проекцию элементов
- [ ] 6.3 Включите capability `threads` только после зелёных тестов
- [ ] 6.4 Добавьте UI guards для `threads=false`. Проверьте остальные операции

## 7. Супервизор и остановка ядра

- [ ] 7.1 Добавьте failing test: задача паникует, супервизор перезапускает её
- [ ] 7.2 Реализуйте `TaskSupervisor` с именем задачи, `JoinHandle` и backoff
- [ ] 7.3 Подключите супервизор к sync, timeline и watcher комнат
- [ ] 7.4 Проверьте отмену задач при `stop`, `logout` и `Drop`
- [ ] 7.5 Публикуйте ошибку задачи в состояние ядра
- [ ] 7.6 Проверьте отсутствие утечки задач после остановки

## 8. Tauri commands и Channels

- [ ] 8.1 Опишите новые команды и каналы в `src-tauri/src/core/`
- [ ] 8.2 Реализуйте команды отправки, edit, reaction и redaction
- [ ] 8.3 Реализуйте команды медиа с raw-ответом
- [ ] 8.4 Реализуйте канал прогресса загрузки
- [ ] 8.5 Реализуйте канал статуса отправки
- [ ] 8.6 Проверьте refcount, начальный snapshot и unsubscribe
- [ ] 8.7 Сгенерируйте привязки `tauri-specta` в `core-tauri/src/generated/`
- [ ] 8.8 Добавьте tests сериализации. Проверьте отсутствие SDK-типов и секретов в payload и логах

## 9. Адаптер `@harrier/core-tauri`

- [ ] 9.1 Реализуйте `send` через IPC и store статусов
- [ ] 9.2 Реализуйте `uploads` с прогрессом и отменой
- [ ] 9.3 Реализуйте `media`. Собирайте `Blob` из байтов
- [ ] 9.4 Реализуйте typing, presence и receipts
- [ ] 9.5 Реализуйте threads
- [ ] 9.6 Проверьте отписку последнего подписчика
- [ ] 9.7 Возвращайте `unsupported` вне профиля
- [ ] 9.8 Добавьте mock IPC tests гонок подписки и ошибок

## 10. UI и capabilities

- [ ] 10.1 Переведите `canWrite` на `writeSurfaces`
- [ ] 10.2 Включите composer и действия в комнатах без шифрования
- [ ] 10.3 Отключите запись в комнату с шифрованием при `crypto=false`
- [ ] 10.4 Подключите медиа, прогресс загрузки и превью
- [ ] 10.5 Подключите UI threads
- [ ] 10.6 Прогоните UI tests с полными capabilities JS. Подтвердите текущее поведение

## 11. Общий write-профиль контракта

- [ ] 11.1 Расширьте JSON-схему профилей с версией
- [ ] 11.2 Добавьте validation tests и ошибку неизвестной версии
- [ ] 11.3 Подключите JS-runner к полному сьюту
- [ ] 11.4 Подключите Rust-runner к публичному `HarrierCore`
- [ ] 11.5 Перенесите сценарии send, edit, reaction и redaction
- [ ] 11.6 Перенесите сценарии upload, download и preview
- [ ] 11.7 Перенесите сценарии threads, typing и receipt
- [ ] 11.8 Добавьте сценарии `unsupported` для комнаты с шифрованием
- [ ] 11.9 Прогоните полный JS-сьют. Подтвердите отсутствие регрессий

## 12. Synapse и CI

- [ ] 12.1 Подготовьте тестовых пользователей и комнаты для записи
- [ ] 12.2 Добавьте интеграцию send, edit, reaction и redaction
- [ ] 12.3 Добавьте интеграцию upload и download
- [ ] 12.4 Добавьте интеграцию threads
- [ ] 12.5 Подключите write-профиль JS и Rust к PR workflow
- [ ] 12.6 Сохраните JS release build обязательной проверкой

## 13. Финальная проверка и документация

- [ ] 13.1 Прогоните `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings` и `cargo test --workspace`
- [ ] 13.2 Прогоните `npm test`, typecheck, lint и client build
- [ ] 13.3 Проверьте `generate:core-types` и `check:core-types` после чистого checkout
- [ ] 13.4 Выполните Rust desktop smoke: отправка, edit, реакция, удаление, вложение, thread
- [ ] 13.5 Выполните JS desktop smoke. Подтвердите отсутствие регрессий
- [ ] 13.6 Обновите `client/packages/README.md` и developer docs
- [ ] 13.7 Обновите issue #63 результатами и ограничениями
- [ ] 13.8 Выполните `openspec validate core-rust-write --strict`
- [ ] 13.9 Спросите пользователя о коммитах и записи в README. Не выполняйте push
