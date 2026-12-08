# CoinQuest implementation plan

1. Establish a Vite + React + TypeScript app with a reusable dark gaming design system and responsive layout primitives.
2. Build the customer experience: marketplace landing page, game top-up flow, rewards, merchandise/cart, authentication, dashboard, and profile.
3. Build the protected admin experience: overview metrics, game/denomination data, transaction review, rewards, merchandise, and customers.
4. Add a local-first service layer with validation, role checks, seeded demo data, and browser persistence so the prototype is fully interactive without external credentials.
5. Add a Prisma schema/seed contract for production persistence, document setup, environment variables, placeholder assets, and sandbox payment boundaries.
6. Verify the production build and exercise the primary customer/admin interactions in the browser.

## Architecture choice

The repository is empty, so this implementation uses Vite + React + TypeScript for the client and a typed local service layer for the runnable demo. The service layer mirrors the server boundary (authentication, authorization, order creation, loyalty allocation, inventory checks) and persists demo state to localStorage. `prisma/schema.prisma` defines the normalized production data model and can be connected to an API/server process when credentials are supplied.
