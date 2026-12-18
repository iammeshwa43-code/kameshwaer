# Kameshwar Operating Contractor

Premium website for a heavy machinery rental and operating contractor business in Gujarat, India.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/kameshwar run dev` — run the frontend
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — session cookie secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS + Framer Motion
- API: Express 5 + express-session
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod, drizzle-zod
- API codegen: Orval (from OpenAPI spec)

## Where things live

- Frontend: `artifacts/kameshwar/src/`
  - `pages/Home.tsx` — full public landing page (all 8 sections)
  - `pages/admin/Login.tsx` — admin login
  - `pages/admin/Dashboard.tsx` — admin dashboard (machines, enquiries, stats)
- API: `artifacts/api-server/src/routes/` — machines, enquiries, stats, auth
- DB schema: `lib/db/src/schema/` — machines.ts, enquiries.ts
- API contract: `lib/api-spec/openapi.yaml`

## Product

- Public landing page: Hero, About, 8 Machine cards (JCB, Excavator, Hydra Crane, Bulldozer, Backhoe Loader, Road Roller, Dumper Truck, Tractor), Why Choose Us, Gallery, Customer Reviews, FAQ, Contact form
- Admin dashboard: Secure login (admin/admin123), machine CRUD, enquiry management, analytics stats
- Features: sticky nav, dark/light mode, smooth scroll animations, loading spinner, back-to-top, floating WhatsApp/Call buttons, mobile responsive, glassmorphism effects

## Architecture decisions

- Session-based auth for admin (express-session with SESSION_SECRET env var)
- All API data fetched via generated React Query hooks from @workspace/api-client-react
- Contact form directly calls createEnquiry API mutation
- Admin protected by checking useGetAdminMe on mount; 401 = redirect to /admin/login

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After any openapi.yaml change, run codegen before touching the frontend
- express-session needs SESSION_SECRET env var (already set as a Replit secret)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
