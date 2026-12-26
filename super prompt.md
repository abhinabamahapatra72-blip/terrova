Project: Terrova, a multi-vendor marketplace (like Amazon) that sells only farming products: seeds, fertilizers, crop protection, tools, irrigation, animal feed.

Stack: pnpm monorepo. Next.js (App Router) + TypeScript (strict) + Tailwind. Supabase (Postgres, Auth, Storage, Realtime, Edge Functions). Razorpay. Zod for validation.

Structure:
- apps/customer, apps/seller, apps/admin, apps/delivery, apps/employee
- packages/ui, packages/db (generated types and queries), packages/shared (roles, order statuses, validation)
- supabase/migrations, supabase/functions

Roles: customer, seller, admin, employee, delivery_partner.

Rules:
- Enforce access with Postgres Row Level Security, not only in the UI.
- Never put secret keys in browser code.
- Calculate prices, tax and totals on the server.
- Order status changes only through server functions, and every change is logged.
- Mobile first. Support English, Hindi and more languages later through translation files.
- Every screen has loading, empty and error states.
- Write tests for payments, stock and permissions.
