# Bulk Repository Update

[![CI](https://github.com/Terramin/Bulk_Repository_update/actions/workflows/ci.yml/badge.svg)](https://github.com/Terramin/Bulk_Repository_update/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.70%2B-orange.svg)](https://www.rust-lang.org/)

![Bulk Repository Update](assets/banner.png)

Параллельное обновление всех git-репозиториев в каталоге — с интерактивным
TUI на Rust. Находит каждый репозиторий, делает `git fetch`, показывает живой
прогресс и приводит рабочую копию к состоянию `origin/<текущая ветка>`.

Проект продолжает идею оригинального shell-скрипта Bulk Repository Update,
но работает параллельно, кроссплатформенно и с полноценным интерфейсом.

## Возможности

- Рекурсивный поиск всех git-репозиториев в текущем каталоге.
- Параллельный `git fetch` с ограничением числа потоков.
- Живой прогресс по каждому репозиторию: проценты, прогресс-бар, спиннер, статус.
- Подсчёт изменений между `HEAD` и `origin/<branch>` (`+N -M`).
- `git reset --hard origin/<branch>` и `git clean -fd` после успешного fetch.
- Прокрутка списка и ручной режим; авто-режим сортирует по приоритету
  (running → error → waiting → done).
- Режим `--no-tui` для логов и перенаправленного вывода.
- Без сторонних крейтов: только стандартная библиотека Rust.
- Windows, Linux и macOS.

## ⚠️ Важно

Программа **разрушительная**. Для каждого репозитория выполняется:

- `git reset --hard origin/<branch>` — локальные коммиты будут потеряны;
- `git clean -fd` — неотслеживаемые файлы и папки будут **удалены**.

Не запускайте её там, где есть незакоммиченная работа, если не уверены,
что она вам не нужна. Сделайте бэкап.

## Требования

- Rust 1.70+ (edition 2021)
- `git` в `PATH`
- Терминал с поддержкой ANSI (Windows 10+, Linux, macOS)

## Сборка и запуск

```sh
git clone https://github.com/Terramin/Bulk_Repository_update.git
cd Bulk_Repository_update
cargo build --release
```

Запустите бинарник в каталоге, где лежат репозитории:

```sh
cd ~/projects
/path/to/Bulk_Repository_update/target/release/git-update-tui
# Windows: target\release\git-update-tui.exe
```

Или сразу через Cargo:

```sh
cargo run --release
```

## Опции

| Опция | Описание |
| --- | --- |
| `-j, --jobs N` | Число параллельных fetch (по умолчанию авто: 8–32 в зависимости от CPU) |
| `--no-tui` | Отключить TUI и печатать построчно |
| `-h, --help` | Показать справку |

Число потоков также можно задать переменной окружения `JOBS`.

## Управление в TUI

| Клавиши | Действие |
| --- | --- |
| `↑` / `↓`, `w` / `s`, `k` / `j` | Прокрутка на строку |
| `PgUp` / `PgDn`, `u` / `d` | Прокрутка на экран |
| `Home` / `End`, `g` / `G` | В начало / в конец |
| `a` | Вернуть автоматический режим |
| `q` / `Enter` | Выход |

Прокрутка доступна и после завершения обновлений.

## Как это работает

1. `find_repos` рекурсивно обходит текущий каталог и собирает папки с `.git`
   (пропуская `node_modules`, `target`, `.venv`, `build` и подобные).
2. Пул потоков разбирает очередь репозиториев.
3. Для каждого выполняется `git fetch --progress origin`; из stderr
   разбираются стадии `Receiving objects`, `Resolving deltas` и
   `Checking out files` и превращаются в проценты.
4. Сравниваются `HEAD` и `origin/<branch>`, при изменениях считается
   `git diff --shortstat`.
5. Рабочая копия сбрасывается на `origin/<branch>` и очищается от
   неотслеживаемых файлов.

## Структура проекта

```
src/
  main.rs      точка входа, разбор аргументов, пул потоков
  git.rs       поиск репозиториев, вызов git, парсинг прогресса
  updater.rs   обновление одного репозитория
  display.rs   TUI: прогресс-бары, перерисовка, прокрутка
  input.rs     клавиатура (Windows / Unix)
  platform.rs  ANSI, размер терминала, обработка Ctrl+C
  state.rs     состояние репозитория
  consts.rs    константы и ANSI-коды
```

## Релизы

Пуш тега вида `v*` запускает CI, собирает бинарники под Windows и Linux
и публикует их на странице Releases: и готовые исполняемые файлы, и архивы.
macOS-сборка не входит в матрицу CI
из-за очередей на hosted-раннерах; проект собирается на macOS из исходников
через `cargo build --release`.

## Лицензия

GPL-3.0-or-later. Полный текст — в файле [LICENSE](LICENSE).

© 2026 Terramin
