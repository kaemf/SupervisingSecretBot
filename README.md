**English** | [Українська](README.uk.md) | [Русский](README.ru.md)

# SupervisingSecretBot

Paid-subscription Telegram bot that sells access to a private Telegram channel through the Lava.top payment API and automatically revokes access when a subscription expires.

## What It Does

- **Dialog FSM in Redis:** routes incoming messages (text, contacts, media, voice) through a custom state-machine middleware (`src/base/architecture.ts`) backed by per-user hashes in Redis.
- **Multi-tier checkout via Lava.top:** collects user email, presents 3 subscription plans (1 month, 6 months, lifetime), lets the user choose a payment rail, creates invoices via Lava.top `POST /api/v2/invoice`, and polls invoice status via `GET /api/v1/invoice`.
- **Automated access lifecycle:** stores expiry dates (`subs` / `unlimit`) per user in Redis and runs a daily background loop (`RegularCheckSubscription` in `src/base/subscription.ts`) that detects expired subscriptions and removes members from the private channel.

## Stack

- **Runtime:** Node.js, TypeScript
- **Bot & HTTP:** Telegraf 4, Express 4, Axios
- **Storage:** Redis 4 (user state & subscription expiry), MongoDB
- **Payments:** Lava.top REST API (`v1`/`v2`)

## Project Structure

```text
src/
├── main.ts                      # Bot bootstrap, handler registration, daily expiry loop
├── base/
│   ├── architecture.ts          # Custom Redis-backed FSM message router
│   ├── payment.ts               # Lava.top invoice creation & status polling
│   ├── subscription.ts          # Subscription storage & 24h expiry checker
│   └── emailHandler.ts          # Email validation before checkout
└── data/
    ├── keyboards.ts             # Telegram reply/inline keyboards
    ├── priceList.ts             # Subscription plan descriptions
    ├── priceTime.ts             # Duration mapping per plan
    └── steps/
        ├── Start.ts             # Entry flow
        ├── AARootHandler.ts     # Core menu & navigation handlers
        └── PaymentHandler.ts    # Email -> tier -> bank rail -> invoice checkout flow
```

## Environment Variables

Create a `.env` file in the project root:

```env
TOKEN=                     # Telegram Bot API token
REDIS_URL=                 # Redis connection string
PRIVATE_TELEGRAM_CHANNEL=  # Target private channel ID
LAVA_API_KEY=              # Lava.top X-Api-Key
_1_MONTH_OFFER=            # Lava.top offer ID (1 month)
_6_MONTH_OFFER=            # Lava.top offer ID (6 months)
_UNLIMIT_OFFER=            # Lava.top offer ID (lifetime)
```

## Local Setup

Requirements: Node.js 18+, Redis, MongoDB.

```bash
npm install
npm run dev     # run via ts-node
npm run build   # compile to dist/
npm start       # run dist/main.js
npm run lint    # ESLint check
```

## License

[MIT](LICENSE)
