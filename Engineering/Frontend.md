---
type: engineering
status: partly built
updated: 2026-12-25
---

# Frontend

The web app in `flael-x/`. Repo: `https://github.com/Hydorgen-Technologies/flael-x.git`, default branch `master`, one commit so far (`feat: initial commit`).

**Status:** set up locally on 2026-12-25. Dependencies installed and `pnpm typecheck` passes. The dev server has not been started, and nothing is tested or deployed.

## Stack

- Next.js 16.5.3 and React 19.3.1, Tailwind 4.3.3, TypeScript 5.9
- TanStack Query, Zustand, react-hook-form with zod, Recharts, Base UI, AOS, lucide-react
- Vitest for tests, ESLint 10, Prettier
- pnpm 12.11.2 (pinned by `packageManager` in `package.json`)

## Run

pnpm is not installed on this machine and `corepack` is missing, so use `npx`:

```sh
cd flael-x
npx pnpm@12.11.2 install
npx pnpm@12.11.2 dev        # http://localhost:3000
npx pnpm@12.11.2 typecheck
npx pnpm@12.11.2 lint
npx pnpm@12.11.2 test
```

## Keep true

- `AGENTS.md` in the repo says this Next.js version has breaking changes. Read `node_modules/next/dist/docs/` before writing code.
- `pnpm-workspace.yaml` sets `allowBuilds` to false for `sharp` and `unrs-resolver`.
- No secrets in notes or commits.

## Loose ends

See [[Open Questions]]: no `.env.example`, and a stray `undefined/` folder is committed.
