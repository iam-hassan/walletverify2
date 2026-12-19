# WalletVerify v2

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![ethers.js](https://img.shields.io/badge/ethers.js-v6-2535A0?logo=ethereum&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white)

A second build of [WalletVerify](https://github.com/iam-hassan/walletverify): the same Web3 wallet approval demo with a public `/send` page, an admin dashboard, a Supabase schema, and a polling watcher bot with Telegram notifications. This repository was used for the follow-up iteration and keeps the full source in one place.

## Features

- **`/send` approval page** — connect MetaMask, preview the token amount, and approve the configured spender contract.
- **`/admin` dashboard** — wallet table with live balances via Moralis, approval indicators, gas estimates, manual and mass withdraw actions, plus a config panel for receiver address and minimum threshold.
- **Watcher bot** — `bot/watcher.js` polls for new approvals/balances and sends Telegram alerts.
- **Supabase schema** — `wallets`, `config`, and `transactions` tables in `supabase/schema.sql`.
- **BEP-20 USDT support** on BNB Smart Chain with ethers.js contract calls.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 14 (App Router), React, TypeScript |
| Styling | Tailwind CSS, Radix + CVA components |
| Web3 | ethers.js, MetaMask |
| Data | Supabase, Moralis |
| Bot | Node.js worker + Telegram Bot API |

## Getting started

```bash
npm install
```

Create `.env.local` (full list in [`ENV_SETUP.md`](./ENV_SETUP.md)):

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
NEXT_PUBLIC_USDT_CONTRACT=0x55d398326f99059fF775485246999027B3197955
NEXT_PUBLIC_SPENDER_ADDRESS=0x...
BSC_RPC_URL=https://bsc-dataseed.binance.org
ADMIN_PASSWORD=choose-a-strong-password
ADMIN_PRIVATE_KEY=0x...
BOT_POLL_INTERVAL_MS=15000
MORALIS_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
```

Run `supabase/schema.sql` in the Supabase SQL editor, then:

```bash
npm run dev      # http://localhost:3000
cd bot && npm install && npm start   # watcher bot
```

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serve production build |
| `npm run lint` | ESLint |

## Project structure

```text
walletverify2/
├── app/
│   ├── page.tsx, send/page.tsx, admin/page.tsx
│   ├── layout.tsx, globals.css
├── components/
│   ├── send/SendForm.tsx
│   ├── admin/WalletTable.tsx, ConfigPanel.tsx
│   └── ui/Toaster.tsx
├── lib/
│   ├── auth.ts, moralis.ts, supabase.ts, cn.ts
├── bot/
│   ├── watcher.js
│   └── package.json
├── supabase/schema.sql
├── ENV_SETUP.md
├── DEPLOYMENT.md
└── .cursor/plans/
```

## Notes

- For the first deployment and active live demo, see [`walletverify`](https://github.com/iam-hassan/walletverify) → [walletverify-sand.vercel.app](https://walletverify-sand.vercel.app). The earlier `walletverify2.vercel.app` URL is no longer online.
- Deployment steps (Supabase → Vercel → Railway bot) are in [`DEPLOYMENT.md`](./DEPLOYMENT.md).
