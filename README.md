# ECO-Buy — Community Buy & Sell Marketplace for Pre-Owned Goods

ECO-Buy is a full-stack circular commerce marketplace built across two separate repositories:

- **Backend (`eco-buy-server`)**: Express.js (ES Modules) + MongoDB native driver (Modular Pattern) + Stripe Checkout + `jose` JWT/JWKS RBAC.
- **Frontend (`eco-buy-client`)**: Next.js App Router + Tailwind CSS + Framer Motion + BetterAuth (MongoDB adapter, email/password) + SweetAlert2 + Recharts + `@google/genai` ECO-Buy Assistant.

## Architecture & Collections

8 MongoDB collections in `MONGODB_DB_NAME` (default `eco_buy`):
`users`, `categories`, `listings`, `orders`, `payments`, `reviews`, `sellerApplications`, `notifications`.

## Quick Start

### 1. Backend (`eco-buy-server`)
```bash
cd eco-buy-server
cp .env.example .env
npm install
npm run db:ping
npm test
npm run dev
```

### 2. Frontend (`eco-buy-client`)
```bash
cd eco-buy-client
cp .env.example .env.local
npm install
npm run typecheck
npm run lint
npm run build
npm run dev
```

## Environment Keys

- **Server (`eco-buy-server/.env`)**: `PORT`, `NODE_ENV`, `MONGODB_URI`, `MONGODB_DB_NAME`, `CLIENT_URL`, `ALLOWED_ORIGINS`, `BETTER_AUTH_URL`, `BETTER_AUTH_JWKS_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `STRIPE_SECRET_KEY`, `STRIPE_CURRENCY`.
- **Client (`eco-buy-client/.env.local`)**:
  - Public: `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_BETTER_AUTH_URL`, `NEXT_PUBLIC_IMGBB_API_KEY`
  - Server-only: `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`, `JWT_SECRET`, `MONGODB_URI`, `MONGODB_DB_NAME`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `CHATBOT_REQUIRE_AUTH`
  - Share the same `MONGODB_URI` and `JWT_SECRET` between server and client so BetterAuth JWT/JWKS verification succeeds.

## Placeholder Test Credentials (Local/Staging Setup)

Create accounts through `/register` (or `POST /api/users/register`):

| Role | Placeholder Email | Placeholder Password | Initial Status |
| :--- | :--- | :--- | :--- |
| Buyer | `buyer.demo@ecobuy.example` | `ChangeMeBuyer123!` | `role: "user"`, active immediately |
| Seller | `seller.demo@ecobuy.example` | `ChangeMeSeller123!` | `role: "seller"`, `sellerStatus: "pending"` until admin approves |
| Admin | `admin.demo@ecobuy.example` | `ChangeMeAdmin123!` | Promote manually in MongoDB `users` (`role: "admin"`) |
