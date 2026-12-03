[English](README.md) | [Українська](README.uk.md) | **Русский**

# SupervisingSecretBot

Telegram-бот платных подписок для продажи доступа в приватный канал через платёжный API Lava.top с автоматическим удалением участников после окончания срока подписки.

## Возможности

- **Диалоговая FSM в Redis:** маршрутизация входящих сообщений (текст, контакты, медиа, голосовые) через собственный state-machine middleware (`src/base/architecture.ts`) с хранением состояния пользователя в Redis.
- **Оплата тарифов через Lava.top:** сбор email, выбор одного из 3 тарифов (1 месяц, 6 месяцев, навсегда), выбор платёжного метода, создание инвойсов (`POST /api/v2/invoice`) и проверка статуса оплаты (`GET /api/v1/invoice`).
- **Контроль доступа:** хранение даты окончания подписки (`subs` / `unlimit`) в Redis и ежедневная фоновая проверка (`RegularCheckSubscription` в `src/base/subscription.ts`), автоматически удаляющая участников из приватного канала по истечении срока.

## Стек

- **Runtime:** Node.js, TypeScript
- **Бот и HTTP:** Telegraf 4, Express 4, Axios
- **Хранилища:** Redis 4 (состояние диалогов и сроки подписок), MongoDB
- **Платежи:** Lava.top REST API (`v1`/`v2`)

## Переменные окружения (`.env`)

```env
TOKEN=                     # Токен Telegram-бота
REDIS_URL=                 # Подключение к Redis
PRIVATE_TELEGRAM_CHANNEL=  # ID приватного канала
LAVA_API_KEY=              # Lava.top X-Api-Key
_1_MONTH_OFFER=            # ID оффера на 1 месяц
_6_MONTH_OFFER=            # ID оффера на 6 месяцев
_UNLIMIT_OFFER=            # ID бессрочного оффера
```

## Локальный запуск

```bash
npm install
npm run dev     # запуск через ts-node
npm run build   # компиляция в dist/
npm start       # запуск dist/main.js
npm run lint    # проверка ESLint
```

## Лицензия

[MIT](LICENSE)
