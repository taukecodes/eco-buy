# PROJECT_CONTEXT.md — ECO-Buy System Reference

## Domain
**ECO-Buy** (CAT_004) is a community buy & sell marketplace for pre-owned goods connecting neighborhood buyers and verified local sellers.

## Backend Modules (`eco-buy-server/src/module/`)
Each module implements `model.js`, `controller.js`, and `route.js`:
- `user`: Registration/login (`bcryptjs` + `jose`), `/me` profile, BetterAuth sync, admin user status management.
- `sellerApplication`: Store onboarding applications (`pending` -> `approved | rejected`), admin review, user status sync.
- `category`: Public category listing with live listing counts (`$lookup`), admin CRUD, delete blocked if listings exist (`409`).
- `listing`: Seller CRUD (`approvalStatus: "pending"` gate), admin moderation, public search/filter/sort/pagination (`q`, `category`, `condition`, `minPrice`, `maxPrice`, `location`, `sort`, `page`, `limit`).
- `order`: Multi-item/single-item order creation, server-computed totals, lifecycle `pending -> confirmed -> shipped -> delivered | cancelled | refunded`.
- `payment`: Stripe Checkout session creation and idempotent `checkout-verify` with atomic `pending -> paid` update and stock sync.
- `review`: Delivered-orders-only verification (`order.status === "delivered"`), unique per `orderId`.
- `notification`: User-scoped notification feed, mark read / mark all read / delete.
- `analytics`: MongoDB aggregation pipelines (`$match`, `$group`, `$project`, `$lookup`, `$sort`) for admin, seller, and buyer dashboards.
- `chat`: Grounded `/api/chat/context` returning active categories and approved listings.

## Frontend Routes (`eco-buy-client/src/app/`)
- Public: `/`, `/listings`, `/listings/[id]`, `/categories`, `/about`, `/contact`, `/login`, `/register`, `/become-seller`, `/not-found`, `/404`, `/unauthorized`.
- Dashboards: `/dashboard/user`, `/dashboard/seller`, `/dashboard/admin`.
- Checkout return: `/payment/success` (Strict Mode guarded `checkout-verify` with timeout & retry).
- API Routes: `/api/auth/[...all]` (BetterAuth) and `/api/chat` (`@google/genai` ECO-Buy Assistant).
