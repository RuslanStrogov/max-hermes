# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Версии сверены с git-тегами и релизами на GitHub.

## [Unreleased]

### Added
- Social preview карточка репозитория (2026-11-26)

### Fixed
- Фильтр собственных сообщений бота: мост больше не обрабатывает апдейты, автором которых является сам бот (ветка `fix/max-self-msg-filter`, 2026-12-04)

## [2.1.0] - 2026-10-27

### Added
- Docker-образ собирается и публикуется в `ghcr.io` через GitHub Actions

### Fixed
- Публичный URL вебхука вынесен в переменную `BRIDGE_PUBLIC_URL` — больше нет хардкода домена (2026-10-15)
- Обрезанный длинный ответ теперь действительно отправляется (раньше уходил исходный текст) (2026-10-01)
- Ответы всегда уходят по `chat_id`, а не по `user_id` — исправлена ошибка `dialog.not.found` в личных сообщениях
- `webhook_server` адаптирован к новой сигнатуре `send_message`
- Персистентность сессии, таймауты, фильтр пустых сообщений, корректная очистка индикатора «Печатает...»

## [2.0.0] - 2026-09-21

### Added
- Bot Commands Menu: регистрация `/start`, `/help`, `/about` через `PATCH /me/commands` и обработка команд без вызова Hermes
- Long Polling (`GET /updates`) и управление подписками (`POST/GET/DELETE /subscriptions`)
- Скачивание вложений из MAX CDN (изображения, видео, аудио, файлы) во временное хранилище
- Отправка изображений, файлов и голосовых сообщений через upload API
- Редактирование (`PUT /messages/{id}`) и удаление (`DELETE /messages/{id}`) сообщений
- Поддержка всех типов апдейтов MAX API: `message_edited`, `message_removed`, `bot_added`, `bot_removed`, `chat_created`
- Inline keyboard builder и ответы на callback
- События групп: `user_added`, `user_removed`, `chat_title_changed`
- Русский блок «Опенсорс» и флаг в футере README, CONTRIBUTING.md, social preview

### Fixed
- Санитайзинг `attachments`: `null` от MAX больше не роняет Pydantic v2
- Смягчён системный промпт, добавлена чистка служебных префиксов в ответах агента
- Цикл `keep-typing`, `typing_off` и контекст `reply_to` в webhook-сервере
- Обрезка ответов под лимит MAX API в 4000 символов
- `max-turns` поднят с 3 до 20 (ошибка «Reached maximum iterations»)
- Игнорирование сообщений ботов, требование `@mention` в групповых чатах
- `load_dotenv(override=True)` — переменные `.env` перекрывают `Environment` systemd
- Дедупликация сообщений и улучшенный парсинг

## [1.2.0] - 2026-06-20

### Added
- Групповые чаты и каналы (issue #4)
- Отправка изображений и файлов через upload API (issues #1, #2)
- Поддержка голосовых сообщений (issue #3)
- Раздел «Связанные проекты» со ссылкой на `max-hermes-plugin`
- Секции «Релизы», «CI/CD», «Git flow»; обновлён roadmap

[1.1.0] - 2026-06-20 — служебный тег на коммите 1.0.0, изменений кода нет.

## [1.0.0] - 2026-06-22

### Added
- Первый релиз: мост MAX Bot API ↔ Hermes Agent
- Webhook-сервер, приём апдейтов через `POST /webhook`
- Пересылка сообщений в Hermes через `hermes chat -q -Q`
- Отправка ответов обратно в MAX, индикатор «Печатает...»
- Белый список пользователей, health check (`/health`) и `/status`
- systemd-сервис, Dockerfile + docker-compose, шаблон Nginx с SSL
- MIT License, `.env.example`, `setup.sh`

## [0.9.0] - 2026-06-20

### Added
- Рефакторинг на общую библиотеку `max-shared` (модели, клиент, конвертер, markdown)
- Пресс-релизы для Telegram, Habr, Reddit/HN
- Блок технологий с иконками в README
- CI/CD: деплой по тегам через SSH, Git flow `main`/`develop`

### Fixed
- Деплой не запускается, если не настроены секреты окружения
- Синтаксическая проверка CI после удаления `src/models.py`, `max_client.py`, `converter.py`