# SplitSmart

Split bills with friends and settle up over UPI, inside the PacPay finance game. Create groups, log shared expenses, let SplitSmart work out the fewest payments needed, and pay each other with a UPI link or QR code. Every account shares one PacPay token balance with the trading arena, missions and store.

## Features

- **Groups and expenses** (`/split`): create groups, add expenses, see who owes whom
- **Debt simplification**: reduces a tangle of IOUs to the minimum number of transfers (`lib/debtSimplifier.ts`)
- **UPI settle-up**: one-tap `upi://pay` deep links and QR codes (`lib/upi.ts`)
- **Recurring expenses** (`/split/recurring`): rent, subscriptions and other repeats
- **CSV export** of a group's expenses
- **PacPay integration**: unified token balance, trading arena (`/arena`), portfolio, missions, store and an AI advisor
- **Accounts**: email or Google sign-in with a unique username set on first login

## Tech stack

Next.js (App Router), React, TypeScript, Tailwind CSS, Zustand, Framer Motion, Firebase Auth + Firestore, Google Gemini, Finnhub.

## Getting started

```bash
git clone https://github.com/rajivagarwal221/SplitSmart.git
cd SplitSmart
npm install
cp .env.example .env.local   # Firebase config, plus Gemini and Finnhub keys
npm run dev                  # http://localhost:3000
```

## Project structure

```text
src/app/          pages: split/, arena/, portfolio/, missions/, store/, profile/, auth/, welcome/
src/lib/          debt simplifier, UPI links, CSV export, Finnhub client
src/services/     Firebase and AI services
src/store/        Zustand stores
splitsmart/       earlier standalone version of the bill splitter
legacy_cra/       original Create React App prototype
cyberpunk_arena/, pacman_theme/   UI design mockups (HTML + screenshots)
```

## Security

Keys go in `.env.local` (ignored by git). `NEXT_PUBLIC_*` values are visible in the browser, so restrict them by domain where the provider allows it.
