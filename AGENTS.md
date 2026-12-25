# AGENTS.md — ECO-Buy Engineering Guide

## Repositories
- `eco-buy-server/` — Express.js ES module REST API (`type: "module"`) with modular structure under `src/module/<name>/`.
- `eco-buy-client/` — Next.js App Router TypeScript + Tailwind CSS + Framer Motion storefront & dashboards.

## Locked Architecture Rules
1. **Brand**: Exclusively **ECO-Buy** across all routes, copy, assets, and metadata.
2. **Auth & RBAC**:
   - BetterAuth (`eco-buy-client/src/lib/auth.ts`) uses MongoDB adapter and email/password only (no OAuth providers).
   - Buy registration -> `role: "user"` active immediately. Sell registration -> `role: "seller"`, `sellerStatus: "pending"` until admin approval.
   - Express middleware (`verifyToken`, `verifyAdmin`, `verifySeller`) enforces Bearer JWT/JWKS/session verification (`401`), admin role (`403`), and DB-checked `role === "seller" && sellerStatus === "approved"` (`403` when pending/rejected/banned).
3. **API Contract**:
   - Errors consistently return `{ success: false, message, code }` with proper HTTP codes (`400`, `401`, `403`, `404`, `409`).
   - Category deletion is blocked (`409 CATEGORY_HAS_LISTINGS`) if any listings reference the category.
   - Listings start as `approvalStatus: "pending"` and require admin approval to appear publicly.
4. **Stripe Payment Idempotency**:
   - `POST /api/payments/checkout-verify` (and `/payments/checkout-verify` alias) checks `session.status === "complete"`, `session.payment_status === "paid"`, `session.metadata.userId === req.user.id`, and amount/currency match against the DB order.
   - Unique partial indexes on `payments.sessionId` and `payments.transactionId` + atomic `pending -> paid` transition guarantee duplicate verification calls return `200` idempotent success.
5. **AI Assistant**:
   - Server-side `src/app/api/chat/route.js` (`nodejs` runtime, `@google/genai`, `store: false`, max 12 messages, server-only `GEMINI_API_KEY` & `GEMINI_MODEL`).
   - Grounded strictly via `src/lib/ai/website-context.js` and live platform data; never invents prices or policies.

## Verification Commands
- Server: `cd eco-buy-server && npm test && npm run db:ping`
- Client: `cd eco-buy-client && npm run typecheck && npm run lint && npm run build`
