# Changelog

Все заметные изменения проекта.
Формат: [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии по [Semantic Versioning](https://semver.org/lang/ru/).

## [0.1.0] - 2026-12-18

Первый релиз Rust-TUI-версии Bulk Repository Update — каноничное продолжение
оригинального shell-скрипта.

### Добавлено

- Интерактивный TUI: прогресс-бары, спиннеры и статусы по каждому репозиторию.
- Рекурсивный поиск git-репозиториев в текущем каталоге.
- Параллельный `git fetch` (опция `-j/--jobs`, переменная окружения `JOBS`).
- Подсчёт изменений `+N -M` между `HEAD` и `origin/<branch>`.
- `git reset --hard origin/<branch>` и `git clean -fd` после успешного fetch.
- Прокрутка списка и ручной режим: `↑/↓`, PgUp/PgDn, Home/End, `a` — авто-режим.
- Режим `--no-tui` для логов и перенаправленного вывода.
- Поддержка Windows, Linux и macOS.
- CI на GitHub Actions и публикация бинарников по тегу `v*`.
- Лицензия GPL-3.0-or-later, README и баннер проекта.

### Изменено

- Проект переписан с shell-скрипта на Rust (edition 2021, без сторонних крейтов).
