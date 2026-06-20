# Пошаговый план внедрения

> Без IP-адресов, паролей, токенов и ключей.  
> Все секреты храните в `.env` на сервере — не коммитьте в git.

---

## Этап 0. Доступ к серверу

**Цель:** SSH работает, можно управлять сервером удалённо.

- [x] Сбросить пароль root через панель u1host (VM Manager → «Изменить пароль»)
- [x] Войти через VNC, добавить публичный SSH-ключ в `/root/.ssh/authorized_keys`
- [x] Проверить вход: `ssh -i ~/.ssh/id_ed25519 root@<SERVER_HOST>`
- [x] При необходимости включить в `/etc/ssh/sshd_config`:
  - `PubkeyAuthentication yes`
  - `PermitRootLogin yes` (или `prohibit-password` после добавления ключа)
- [x] Перезагрузить SSH: `systemctl reload ssh`

**Критерий готовности:** вход по ключу без пароля.

---

## Этап 1. Аудит и бэкап

**Цель:** понять текущее состояние, не потерять рабочий VPN.

### 1.1 Сбор информации

```bash
# Ресурсы
free -h && df -h /

# Контейнеры
docker ps -a

# Peers AWG
docker exec amnezia-awg2 awg show

# Порты
ss -tulpn
```

Зафиксировать:
- количество peers
- какие порты заняты
- есть ли уже панель/API

### 1.2 Бэкап AWG (обязательно перед изменениями)

```bash
mkdir -p /root/backups
docker commit amnezia-awg2 awg-backup:$(date +%F)
# опционально: docker exec amnezia-awg2 awg showconf awg0 > /root/backups/awg-$(date +%F).conf
```

**Критерий готовности:** образ `awg-backup:YYYY-MM-DD` существует.

---

## Этап 2. Запуск web-панели (amneziavpnphp)

**Цель:** админка для управления клиентами, сроками и лимитами.

### 2.1 Подготовка

```bash
cd /root/amneziavpnphp
cp .env.example .env
```

Отредактировать `.env` (значения — свои, не коммитить):

| Переменная | Описание |
|---|---|
| `ADMIN_EMAIL` | Email администратора |
| `ADMIN_PASSWORD` | Надёжный пароль (не admin123) |
| `JWT_SECRET` | Случайная строка (`openssl rand -hex 32`) |
| `DB_PASSWORD` | Пароль MySQL |
| `DB_ROOT_PASSWORD` | Root-пароль MySQL |
| `DEFAULT_LOCALE` | `ru` |

### 2.2 Запуск

```bash
docker compose up -d --build
docker compose exec web composer install
docker compose ps
```

Панель: `http://<SERVER_HOST>:8082`

### 2.3 Первичная настройка

1. Войти в панель (ADMIN_EMAIL / ADMIN_PASSWORD из `.env`)
2. **Servers → Add Server**
   - Host: `<SERVER_HOST>` или `127.0.0.1`
   - SSH port: `22`
   - User: `root`
   - Auth: SSH key
3. Импортировать существующих peers (если доступен import)
4. Проверить: список клиентов совпадает с `awg show`

**Критерий готовности:** панель открывается, клиенты видны, можно создать тестового peer.

---

## Этап 3. Автоматика (cron)

**Цель:** просроченные и перелимитные отключаются без ручного вмешательства.

### 3.1 Добавить cron на хосте

```bash
crontab -e
```

```cron
# Проверка срока — каждые 15 минут
*/15 * * * * docker compose -f /root/amneziavpnphp/docker-compose.yml exec -T web php /var/www/html/bin/check_expired_clients.php >> /var/log/amnezia-expired.log 2>&1

# Проверка лимита трафика — каждые 15 минут
*/15 * * * * docker compose -f /root/amneziavpnphp/docker-compose.yml exec -T web php /var/www/html/bin/check_traffic_limits.php >> /var/log/amnezia-traffic.log 2>&1
```

### 3.2 Проверка

```bash
docker compose -f /root/amneziavpnphp/docker-compose.yml exec web php /var/www/html/bin/check_expired_clients.php
```

**Критерий готовности:** скрипты выполняются без ошибок, логи пишутся.

---

## Этап 4. Telegram-бот (MVP монетизации)

**Цель:** пользователи выбирают тариф, админ подтверждает оплату.

### 4.1 Подготовка

1. Создать бота через [@BotFather](https://t.me/BotFather) → получить `TELEGRAM_BOT_TOKEN`
2. Узнать свой Telegram ID (например, [@userinfobot](https://t.me/userinfobot))
3. Подготовить текст реквизитов для оплаты

### 4.2 Развёртывание бота

```bash
mkdir -p /root/vpn-billing-bot
cd /root/vpn-billing-bot
# скопировать код бота, создать .env:
```

`.env` бота (не коммитить):

| Переменная | Описание |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Токен от BotFather |
| `ADMIN_TELEGRAM_IDS` | ID админов через запятую |
| `PANEL_API_URL` | `http://127.0.0.1:8082/api` |
| `PANEL_API_TOKEN` | JWT из панели |
| `PAYMENT_DETAILS` | Текст реквизитов для пользователей |

### 4.3 Запуск (systemd или Docker)

```bash
# пример systemd
systemctl enable vpn-billing-bot
systemctl start vpn-billing-bot
```

### 4.4 Функции MVP

| Функция | Статус |
|---|---|
| `/start` — регистрация | реализовать |
| `/buy` — выбор тарифа | реализовать |
| `/status` — срок подписки | реализовать |
| Заявка на оплату → админ | реализовать |
| Подтверждение → создание peer | реализовать |
| Выдача конфига/QR | реализовать |

**Критерий готовности:** тестовый пользователь проходит путь от `/buy` до получения конфига.

---

## Этап 5. Безопасность

**Цель:** панель и API не доступны всем подряд.

- [ ] Ограничить 8082/tcp firewall — только ваш IP
- [ ] Сменить дефолтный пароль админа панели
- [ ] Каждому пользователю — отдельный peer (не один конфиг на всех)
- [ ] SSH: по возможности только ключ, пароль отключить
- [ ] `.env` файлы — права `600`, не в git

```bash
# пример ufw
ufw allow 22/tcp
ufw allow <VPN_UDP_PORT>/udp
ufw allow from <YOUR_IP> to any port 8082
ufw enable
```

**Критерий готовности:** панель недоступна с произвольного IP.

---

## Этап 6. Тестирование

| # | Тест | Ожидание |
|---|---|---|
| 1 | Создать клиента в панели | Peer появился в AWG |
| 2 | Установить срок 1 день назад | Cron отключил peer |
| 3 | `/buy` в боте | Заявка ушла админу |
| 4 | Подтвердить оплату | Клиент создан, конфиг выдан |
| 5 | VPN подключение | Туннель работает |

---

## Этап 7. v2 — автоматические платежи (позже)

- [ ] CryptoBot / NOWPayments
- [ ] ЮKassa / Robokassa
- [ ] Webhook → автопродление без админа

---

## Чеклист «готово к продакшену»

- [ ] SSH по ключу
- [ ] Бэкап AWG
- [ ] Панель на 8082
- [ ] Cron срок + трафик
- [ ] Telegram-бот
- [ ] Firewall
- [ ] Тестовый клиент прошёл полный цикл
- [ ] Документация актуальна

---

## Переменные окружения (шаблон)

Создайте на сервере `.env` — **не добавляйте в git**:

```env
# Панель
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=<CHANGE_ME>
JWT_SECRET=<RANDOM_HEX_32>
DB_PASSWORD=<CHANGE_ME>
DB_ROOT_PASSWORD=<CHANGE_ME>

# Telegram-бот
TELEGRAM_BOT_TOKEN=<FROM_BOTFATHER>
ADMIN_TELEGRAM_IDS=<YOUR_TELEGRAM_ID>
PANEL_API_URL=http://127.0.0.1:8082/api
PANEL_API_TOKEN=<JWT_FROM_PANEL>
PAYMENT_DETAILS=Реквизиты для оплаты...
```

---

## Связанные документы

- [AUDIT_REPORT.md](AUDIT_REPORT.md) — результаты проверки сервера
- [ARCHITECTURE.md](ARCHITECTURE.md) — стек и схемы
- [BUSINESS_PROCESS.md](BUSINESS_PROCESS.md) — бизнес-процесс
