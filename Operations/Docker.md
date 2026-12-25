---
type: operations
status: live
updated: 2026-12-25
---

# Docker

How to run the whole FLAEX stack in containers on one machine. Apps: [[Backend]], [[Dashboard]], [[Frontend]].

**Status:** built and running locally on 2026-12-25. All four services start, the API reports healthy, and the storefront, dashboard and API answer on their ports. **Local development only.** Nothing here is a deployment ([[Open Questions]]).

## Run

From `FLAEX/` (the folder above the repos):

```sh
cp .env.example .env        # then set the MySQL passwords
docker compose up -d --build
docker compose ps
docker compose down         # stop; add -v to also delete the database
```

`docker-compose.yml` and `.env.example` live in `FLAEX/`, which is **not a git repo**, so they are not on GitHub. The `.env` holds real passwords and is never committed. Compose project name: `flaex-stack`.

## Services

| Service | Image built from | Address | Notes |
|---|---|---|---|
| `web` | `flael-x/Dockerfile` | http://localhost:3000 | Next.js, `next start`. `NEXT_PUBLIC_SITE_URL` is baked in at build |
| `dashboard` | `Dashboard/Dockerfile` | http://localhost:3100 | Built with pnpm, served by nginx (`Dashboard/nginx.conf`, falls back to `index.html` for React Router) |
| `api` | `Backend/Dockerfile` | http://localhost:5100 | Runs with `--migrate`, so tables are created on start. `/livez`, `/healthz`, `/swagger` |
| `db` | `mysql:8.4` | `127.0.0.1:3307` | Data in the `mysql_data` volume. Containers reach it as `db:3306` |

Ports come from `.env`: `WEB_PORT`, `DASHBOARD_PORT`, `API_PORT`, `DB_HOST_PORT`. The database default is **3307**, not 3306, because a MySQL on the developer machine already uses 3306. The API's CORS list is set from the web and dashboard ports.

## Things to know

- **Dashboard mode is fixed at build.** `DASHBOARD_API_MODE=mock` (default) uses sample data. `api` calls the API, and sign-in takes a pasted JWT because there is no identity provider yet. After changing it, run `docker compose up -d --build dashboard`. The API address is called from the browser, so it is `http://localhost:${API_PORT}`, not a service name.
- **The storefront is not connected to the API.** It has no API address setting ([[Open Questions]]).
- **The product list is empty** on a fresh database. Only the products endpoint exists.
- **`Backend/docker-compose.yml` still works alone** for just the API and database. Do not run both at once on the same ports.
- **The images build from the working tree**, including uncommitted changes.
- Containers run as non-root. The API image is Alpine with `wget` for its health check.

## Not done

- No production setup: no HTTPS, no reverse proxy, no secrets manager, no image registry, no CI.
- The new Dockerfiles in `Dashboard/` and `flael-x/` are not committed ([[Decision Log]] has where the repos are).
