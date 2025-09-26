# Ecom Starter (Next.js + Stripe + Prisma/SQLite)

## Setup (local)

1. Install dependencies
   npm install

2. Copy .env
   cp .env.example .env
   Edit .env and set STRIPE keys (publishable, secret) and STRIPE_WEBHOOK_SECRET.

3. Prisma setup
   npx prisma generate
   npx prisma migrate dev --name init

4. Seed products (optional)
   npx prisma studio

5. Run dev server
   npm run dev

6. Stripe webhook (local)
   stripe listen --forward-to localhost:3000/api/webhook
   Copy webhook secret into .env as STRIPE_WEBHOOK_SECRET
