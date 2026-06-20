# Amnezia VPN — учёт пользователей и монетизация

Документация по внедрению системы учёта клиентов и монетизации для сервера Amnezia VPN (AmneziaWG).

## Содержание

| Документ | Описание |
|---|---|
| [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) | Отчёт по проверке сервера (без секретов) |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Стек, архитектура, модель данных |
| [docs/BUSINESS_PROCESS.md](docs/BUSINESS_PROCESS.md) | Бизнес-процесс и роли |
| [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md) | Пошаговый план внедрения |

## Статус

| Этап | Статус |
|---|---|
| SSH-доступ | выполнено |
| Аудит сервера | выполнено |
| Выбор стека | выполнено |
| Запуск панели | ожидает |
| Telegram-бот | ожидает |
| Cron / автоматика | ожидает |

## Быстрый старт

1. Прочитайте [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md)
2. Подготовьте переменные окружения (см. `.env.example` на сервере панели)
3. Выполняйте шаги по порядку — не пропускайте бэкап AWG
