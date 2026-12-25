# FLAEX project memory

> **This folder (`/Users/deimos/Desktop/CODE/FLAEX/Context/`) is the canonical store for all FLAEX project context, memory and decisions.**
> Every Claude thread and session working on FLAEX reads from here first and writes new notes, decisions and facts back here (rule set by Ugochukwu, 2026-12-25). Follow [[Writing Rules]].

## The product

**FLAEL X online store** (folder `FLAEX`, repo `flael-x`): a premium, discreet e-commerce site and installable PWA for adults in Nigeria to buy sexual wellness and lifestyle products. Naira pricing, OPay payment, plain-package delivery, neutral billing name. *Closer, on your terms.* Full scope: [[PRD V1]], summarised from `Product/FLAEL X Website PRD.pdf`.

## Where things stand (2026-12-25)

- **PRD:** v1.0 draft dated 2026-12-20, for shareholder review. Not approved yet ([[Open Questions]]).
- **Set up:** the frontend repo is cloned and its dependencies are installed; `pnpm typecheck` passes ([[Frontend]]).
- **Backend:** a .NET API skeleton in the same architecture as the Mukuru Loans service, with one working slice (products). Tested against a real MySQL, not deployed, not connected to the frontend ([[Backend]]).
- **Dashboard:** a React admin and back office with role-based areas. Products and offline sales work on sample data, other areas are placeholders from the PRD. Not deployed, not yet run against the API ([[Dashboard]]).
- **Brand:** the kit was added 2026-12-25 and is the brand ([[Brand Kit]]). The storefront and the dashboard both follow it. The dashboard's status colours are our own, not the kit's.
- **Blocking build:** OPay's written confirmation that it accepts the product category, and the build approach (hosted platform or custom). Both are in [[Open Questions]]. The backend is a custom build, which assumes that question is answered "custom".
- **Not yet recorded:** deployment, launch date and budget.

## Code

| Folder | What | Stack |
|---|---|---|
| `flael-x/` | Frontend (repo `Hydorgen-Technologies/flael-x`, branch `master`) | Next.js 16, React 19, Tailwind 4, TanStack Query, Zustand, pnpm ([[Frontend]]) |
| `Dashboard/` | Admin and back office (repo `Hydorgen-Technologies/FLAEL-X-DASHBOARD`, branch `main`) | Vite, React 19, TypeScript, Tailwind 4, TanStack Query ([[Dashboard]]) |
| `Backend/` | API (repo `Hydorgen-Technologies/FLAEL-X-BACKEND`, branch `main`) | .NET 10, ASP.NET Core, EF Core on MySQL, FluentMigrator ([[Backend]]) |

## Map

### Product
- [[PRD V1]]: requirements, the source of truth for scope (draft, from the PDF in the same folder)

- [[Brand Kit]]: colours, type, logo rules, voice, and where the code does and does not follow them. Source files in `FLAEL X brand kit/`

### Engineering
- [[Frontend]]: how the repo is set up and what to keep true
- [[Dashboard]]: the React back office, its two modes, what works and what is a placeholder
- [[Backend]]: the .NET API, its architecture, what is tested and what is not built

### Operations
- [[Docker]]: run the whole stack (web, dashboard, API, database) with one `docker compose up`

### Decisions
- [[Decision Log]] · [[Open Questions]]

### Other
- [[Writing Rules]]

## Layout

```
Context/
├── MEMORY.md        start here
├── Product/         PRD, the PDF it came from, and the brand kit note
├── FLAEL X brand kit/  logo, print and social files and the guidelines PDF
├── Features/
├── Engineering/
├── Operations/
├── Decisions/
├── Reviews/
├── Plans/
└── Templates/
```

The folder is also an Obsidian vault (`.obsidian/`).
