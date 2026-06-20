# Архитектура и стек

## Выбранный стек

| Слой | Компонент | Назначение |
|---|---|---|
| VPN | `amnezia-awg2` | Туннель AmneziaWG (уже работает) |
| Управление | [amneziavpnphp](https://github.com/infosave2007/amneziavpnphp) | Клиенты, срок, лимит, QR, REST API |
| БД | MySQL 8 (Docker) | Хранение клиентов и настроек |
| Автоматика | Cron | Отключение просроченных и перелимита |
| Монетизация | Telegram-бот (Python) | Тарифы, заявки, выдача конфигов |
| Доп. VPN | `amnezia-xray` | Не трогаем (443/tcp) |

### Почему не amnezia-panel + PostgreSQL

- Требует больше RAM (~2 GB на VPS впритык)
- Конфликт с 443/tcp (занят Xray)
- `amneziavpnphp` уже скачан на сервер и покрывает нужный функционал

## Схема компонентов

```mermaid
flowchart TB
    subgraph users [Пользователи]
        TG[Telegram бот]
        VPNClient[Amnezia клиент]
    end

    subgraph server [VPS сервер]
        Panel[amneziavpnphp :8082]
        MySQL[(MySQL)]
        Cron[Cron каждые 15 мин]
        BotSvc[Telegram Bot Service]
        AWG[amnezia-awg2]
        Xray[amnezia-xray :443]
    end

    subgraph admin [Администратор]
        WebUI[Web-панель]
        TGAdmin[Telegram админ-кнопки]
    end

    TG --> BotSvc
    BotSvc --> Panel
    BotSvc --> MySQL
    WebUI --> Panel
    TGAdmin --> BotSvc
    Panel --> MySQL
    Panel --> AWG
    Cron --> Panel
    VPNClient --> AWG
    VPNClient -.-> Xray
```

## Модель данных (монетизация)

```mermaid
erDiagram
    TelegramUser ||--o{ PaymentRequest : creates
    TelegramUser ||--o| VpnClient : has
    Tariff ||--o{ PaymentRequest : selected
    PaymentRequest ||--o| Subscription : activates
    VpnClient ||--|| PanelClient : synced

    TelegramUser {
        bigint telegram_id
        string username
        string status
    }
    Tariff {
        string name
        int days
        bigint traffic_limit
        decimal price
    }
    PaymentRequest {
        string status
        datetime created_at
    }
    Subscription {
        datetime expires_at
        string status
    }
    VpnClient {
        string peer_name
        bool enabled
    }
```

## Порты и firewall (целевое состояние)

| Порт | Протокол | Сервис | Доступ |
|---|---|---|---|
| 22 | tcp | SSH | ограничить по IP |
| VPN | udp | amnezia-awg2 | публичный |
| 443 | tcp | amnezia-xray | публичный |
| 8082 | tcp | web-панель | только admin IP или VPN |
| 3307 | tcp | MySQL | только localhost/Docker |

## Структура файлов на сервере (целевая)

```
/root/
├── amneziavpnphp/          # web-панель (Docker Compose)
├── vpn-billing-bot/        # Telegram-бот монетизации
└── backups/                # бэкапы AWG

/opt/amnezia/
├── amnezia-awg2/
└── amnezia-xray/
```
