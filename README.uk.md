[English](README.md) | **Українська** | [Русский](README.ru.md)

# SupervisingSecretBot

Telegram-бот платних підписок для продажу доступу до приватного каналу через платіжний API Lava.top з автоматичним видаленням учасників після завершення терміну підписки.

## Можливості

- **Діалогова FSM у Redis:** маршрутизація вхідних повідомлень (текст, контакти, медіа, голосові) через власний state-machine middleware (`src/base/architecture.ts`) зі збереженням стану користувача в Redis.
- **Оплата тарифів через Lava.top:** збір email, вибір одного з 3 тарифів (1 місяць, 6 місяців, безліміт), вибір платіжного методу, створення інвойсів (`POST /api/v2/invoice`) і перевірка статусу оплати (`GET /api/v1/invoice`).
- **Контроль доступу:** збереження дати завершення підписки (`subs` / `unlimit`) у Redis і щоденна фонова перевірка (`RegularCheckSubscription` у `src/base/subscription.ts`), яка автоматично прибирає користувачів із приватного каналу після закінчення терміну.

## Стек

- **Runtime:** Node.js, TypeScript
- **Бот та HTTP:** Telegraf 4, Express 4, Axios
- **Сховища:** Redis 4 (стан діалогів і терміни підписок), MongoDB
- **Платежі:** Lava.top REST API (`v1`/`v2`)

## Змінні середовища (`.env`)

```env
TOKEN=                     # Токен Telegram-бота
REDIS_URL=                 # Підключення до Redis
PRIVATE_TELEGRAM_CHANNEL=  # ID приватного каналу
LAVA_API_KEY=              # Lava.top X-Api-Key
_1_MONTH_OFFER=            # ID офера на 1 місяць
_6_MONTH_OFFER=            # ID офера на 6 місяців
_UNLIMIT_OFFER=            # ID безлімітного офера
```

## Локальний запуск

```bash
npm install
npm run dev     # запуск через ts-node
npm run build   # компіляція у dist/
npm start       # запуск dist/main.js
npm run lint    # перевірка ESLint
```

## Ліцензія

[MIT](LICENSE)
