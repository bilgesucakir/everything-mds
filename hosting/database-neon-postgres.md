---
domain: backend, ops
part: stack-rules
summary: Postgres on Neon for an API - connection choice, migrations, roles, free plan behaviour
adapt: Only if using Neon; the migration and role rules apply to any Postgres.
---

# Postgres on Neon

Facts checked 2026-11-29. Plans, limits and screens change; confirm items marked (check).

## Connection

- Neon offers a **direct** host and a **pooled** host (PgBouncer in transaction mode) (check). A server that keeps its own small connection pool can use the direct host, also for migrations.
- Require TLS (`sslmode=require`).
- Put the database in the same region as the API. The region cannot be changed later (check).
- Connection string and password live in environment variables and a password manager, never in the repository or chat.

## Migrations

- Schema changes are versioned migrations, applied the same way in every environment.
- Never edit an applied migration; add a new one.
- Try a risky migration on a database branch (an instant copy) first (check).
- Check that your migration tool supports the Postgres version you pick.

## Roles

- The running API uses a role that can read and write data but cannot change the schema. Migrations use the owner role.

## Free plan behaviour

- The database sleeps after a short idle time and wakes on the next connection, so the first query is slow (check).
- Compute, storage and traffic are limited; know what happens at the limit (check).
- Use a paid plan with a spending alert for real users, and test a restore from backup.
