# FLAEX project memory

> **This folder (`/Users/deimos/Desktop/CODE/FLAEX/Context/`) is the canonical store for all FLAEX project context, memory and decisions.**
> Every Claude thread and session working on FLAEX reads from here first and writes new notes, decisions and facts back here (rule set by Ugochukwu, 2026-12-25). Follow [[Writing Rules]].

## The product

**FLAEL X online store** (folder `FLAEX`, repo `flael-x`): a premium, discreet e-commerce site and installable PWA for adults in Nigeria to buy sexual wellness and lifestyle products. Naira pricing, OPay payment, plain-package delivery, neutral billing name. *Closer, on your terms.* Full scope: [[PRD V1]], summarised from `Product/FLAEL X Website PRD.pdf`.

## Where things stand (2026-12-25)

- **PRD:** v1.0 draft dated 2026-12-20, for shareholder review. Not approved yet ([[Open Questions]]).
- **Set up:** the frontend repo is cloned and its dependencies are installed; `pnpm typecheck` passes ([[Frontend]]).
- **Backend:** a .NET API skeleton in the same architecture as the Mukuru Loans service, with one working slice (products). Tested against a real MySQL, not deployed, not connected to the frontend ([[Backend]]).
- **Blocking build:** OPay's written confirmation that it accepts the product category, and the build approach (hosted platform or custom). Both are in [[Open Questions]]. The backend is a custom build, which assumes that question is answered "custom".
- **Not yet recorded:** deployment, launch date and budget.

## Code

| Folder | What | Stack |
|---|---|---|
| `flael-x/` | Frontend (repo `Hydorgen-Technologies/flael-x`, branch `master`) | Next.js 16, React 19, Tailwind 4, TanStack Query, Zustand, pnpm ([[Frontend]]) |
| `Backend/` | API (own local git repo, branch `main`, no remote yet) | .NET 10, ASP.NET Core, EF Core on MySQL, FluentMigrator ([[Backend]]) |

## Map

### Product
- [[PRD V1]]: requirements, the source of truth for scope (draft, from the PDF in the same folder)

### Engineering
- [[Frontend]]: how the repo is set up and what to keep true
- [[Backend]]: the .NET API, its architecture, what is tested and what is not built

### Decisions
- [[Decision Log]] · [[Open Questions]]

### Other
- [[Writing Rules]]

## Layout

```
Context/
├── MEMORY.md        start here
├── Product/         PRD and the PDF it came from
├── Features/
├── Engineering/
├── Operations/
├── Decisions/
├── Reviews/
├── Plans/
└── Templates/
```

The folder is also an Obsidian vault (`.obsidian/`).
