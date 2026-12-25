---
type: engineering
status: partly built
updated: 2026-12-25
---

# Dashboard

The React admin and back office in `Dashboard/` (repo `Hydorgen-Technologies/FLAEL-X-DASHBOARD`, branch `main`). Product scope: [[PRD V1]] "Admin and operations" and "Users and roles". API: [[Backend]]. Run commands and the area table are in the repo's `README.md`.

**Status:** set up on 2026-12-25. Typecheck, lint, 25 tests and the production build pass. Not deployed. **Not yet run against the real API.**

## Stack and decisions

- Vite, React 19, TypeScript, Tailwind 4, React Router, TanStack Query, react-hook-form with zod. Same family as the AETHON dashboard, chosen by Ugochukwu's request for a ReactJs dashboard.
- Two modes: sample data (default) and `VITE_API_MODE=api`. Pages call `src/lib/api`, which picks the real client or the mock, so pages do not change when the API grows.
- Roles come from the PRD: Owner, Admin, Operations, Content editor. `src/lib/nav.ts` holds who sees which area.
- The menu hides areas by role. **Only the API grants access.** A hidden button is not protection.
- Sign-in has no identity provider yet (see [[Open Questions]]). Sample mode picks a role. API mode takes a pasted JWT held in memory only.

## What works

- Products: list, search, add. Add matches the backend's ManageCatalog policy (Owner, Admin, Operations).
- Today: a work queue and a 14-day sales chart on **sample figures**. Only the low-stock list is real (it reads the product list).
- Offline sales (PRD US-09): records a sale and takes stock off the shelf, in the browser session only.
- Every other area in the PRD (orders, inventory, customers, promotions, content, delivery, reports, audit log, users and roles) is a placeholder page listing what the PRD needs. Each needs backend work first.

## Gaps to close

- The API lists published products only, so drafts show in sample mode only. It needs an admin list endpoint.
- No orders, payments, offline-sales or audit endpoints exist, so those screens cannot go live.
- Admin two-factor login (PRD) needs the identity provider.
- **On the brand kit** since 2026-12-25 ([[Brand Kit]]): aubergine, shell, rose and claret in `src/styles.css`, Tenor Sans and Jost, and the official logo SVGs in `src/assets/brand/`. Status colours (success, warning, danger) are our own because the kit has none. New UI uses these tokens, never raw hex. Not yet looked at on a phone, and the other pages beyond Today and sign-in were not checked by eye.
- CORS: the dashboard runs on port 3100, so the backend's development origin list includes it.

## Keep true

- A new area gets a row in `src/lib/nav.ts` with its roles, and the matching rule on the API.
- Money is naira, formatted in `src/lib/format.ts`.
