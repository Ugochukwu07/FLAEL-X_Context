---
type: engineering
status: partly built
updated: 2026-12-25
---

# Backend

The .NET API in `Backend/` (repo `Hydorgen-Technologies/FLAEL-X-BACKEND`, branch `main`). Frontend: [[Frontend]]. Product scope: [[PRD V1]]. The repo's own `README.md` has the run commands and the full configuration table; this note holds the decisions and what to keep true.

**Status:** set up on 2026-12-25. One slice works: products (list, get by slug, create). Built and tested on this machine; **not deployed, and not connected to the frontend**.

## Stack and decisions

- .NET 10 (SDK 10.0.405 here), ASP.NET Core controllers, EF Core 9 with Pomelo MySQL, FluentMigrator for the schema, FluentValidation, Serilog, Swashbuckle, Asp.Versioning (`/api/v1`).
- **Architecture copied from the Mukuru Loans service** (Ugochukwu asked, 2026-12-25): Api, Application, Domain, Infrastructure, Services, Shared projects; repository plus unit of work over one `AppDbContext`; one JSON error shape. No code copied, and none of Mukuru's private packages are used.
- **MySQL** follows that reference. **Chosen while building, not confirmed for FLAEX** ([[Open Questions]]).
- Schema is built by FluentMigrator (`--migrate`), never by EF. Text columns must be `varchar` through `AsCustom`: `AsString` makes `NVARCHAR`, which MySQL stores as utf8mb3 (found and fixed on 2026-12-25).
- Auth is plain JWT bearer. The identity provider is not chosen, so no real login works yet. Roles come from the PRD: Owner, Admin, Operations, Content editor. `POST /products` needs Owner, Admin or Operations.
- Left out of the reference until a PRD feature needs them: SQS worker, cron jobs, AWS, Redis, idempotency, Sentry, Prometheus (the repo README has the list and the reasons).

## Keep true

- Controllers stay thin. Rules live in `Flaex.Infrastructure/Services`, behind interfaces in `Flaex.Application`.
- Every save writes an `AuditTrails` row and stamps `CreatedBy`/`UpdatedBy`; deletes are soft. Do not bypass `AppDbContext.SaveChangesAsync`.
- Errors always use the `ErrorResponse` shape; production never returns exception messages for 500s.
- No secrets in `appsettings*.json`. The database password comes from `DB_CONNECTION` or `dotnet user-secrets`.
- Slug and SKU stay unique across soft-deleted rows.

## Tested

- 32 unit tests (service, validator, audit and soft delete, error middleware) pass.
- 7 integration tests pass against a real MySQL 8.4 container (migration, health check, auth 401/403, validation 400, create, read, 409, draft hidden, audit row). They skip unless `FLAEX_TEST_DB` is set.
- The Docker image builds and the full stack ran in containers (2026-12-25): `/livez` 200, `/healthz` healthy with the MySQL check, public products list, 404 and 401 error shapes correct, process runs as non-root (uid 1654). Only checked on this machine.
- Build has 0 warnings after pinning `MySqlConnector` 2.6.1 (2.4.0 has a known advisory).

## Not built

Everything else in the PRD: categories, variants, photos, cart, checkout, OPay payments and webhooks, delivery fees, orders, accounts, discounts, reports, email and SMS, the age gate. The frontend does not call this API yet.
