# CoinQuest

CoinQuest is a responsive gaming commerce prototype for game top-ups, loyalty rewards, and gaming merchandise. It ships as a polished runnable demo with a local-first service boundary and a normalized Prisma schema for production persistence.

## Run locally

```bash
npm install
npm run dev
```

Then open `http://127.0.0.1:5173/` (or the alternate port shown in the terminal). If the port is already in use, Vite automatically selects the next available port. Stop the server with `Ctrl+C`.

Important: do not double-click `index.html` or open it with a `file:///` URL. The page will be blank because React and Vite modules must be served by the development server. Always run `npm run dev` first and open the `http://127.0.0.1:PORT/` URL printed in the terminal.

Useful checks:

```bash
npm run typecheck
npm run build
npm run preview
```

The app persists demo account, cart, and order state in the browser so the primary flows work without payment credentials.

## Upload to GitHub

From the project folder:

```bash
git init
git add .
git commit -m "Initial CoinQuest application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME/YOUR_REPOSITORY` with the GitHub repository you created. Do not commit `.env`, `node_modules`, or `dist`; they are already excluded by `.gitignore`.

If this folder is already connected to a GitHub repository, use `git remote -v` to check it, then run `git add .`, `git commit`, and `git push` instead of adding a second remote.

## Deploy to Vercel

Option A — Vercel dashboard:

1. Push the project to GitHub.
2. Import the repository at [vercel.com/new](https://vercel.com/new).
3. Keep the detected framework as Vite.
4. Use `npm run build` as the build command and `dist` as the output directory if Vercel asks.
5. Deploy.

Option B — Vercel CLI:

```bash
npm install -g vercel
vercel
vercel --prod
```

`vercel.json` is included for the Vite build and client-side fallback. This makes the deployed app load correctly when a visitor refreshes the homepage or an in-app view.

## Demo access

- Customer: use any email and password in the login modal.
- Admin: `admin@coinquest.ph` with any password, then open Dashboard from the profile menu. The admin experience is intentionally separated from customer navigation.

## Production persistence

`prisma/schema.prisma` contains the normalized Users, profiles, games, configurable account fields, denominations, payment records, transactions, loyalty ledger, membership tiers, rewards, merchandise, inventory, promotions, and audit logs. Set `DATABASE_URL` in `.env`, then run your preferred Prisma migration flow before connecting an API server.

The current client uses `localStorage` as a sandbox adapter; it does not claim to process real payments or deliver game credits. Replace the adapter with server endpoints and a payment/top-up provider integration before production. Never mark an order paid from a browser-only action.

## Placeholder images

Add the supplied PNGs under `public/assets/` using the exact filenames in the brief. For example, put `mobile-legends-cover.png` at `public/assets/games/mobile-legends-cover.png` and `product-placeholder-1.png` at `public/assets/merchandise/product-placeholder-1.png`. The reusable `Placeholder` component falls back to a branded visual tile when a file is missing, so swapping images never requires code changes. See [public/assets/README.md](public/assets/README.md) for the path guide.

## Remaining integrations

1. Server session authentication with hashed passwords and role middleware.
2. PostgreSQL/SQLite Prisma client wiring and migrations.
3. GCash, Maya, card, and bank-transfer payment provider credentials/webhooks.
4. Official game top-up provider APIs and delivery status callbacks.
5. Object storage for uploaded game/product imagery.
