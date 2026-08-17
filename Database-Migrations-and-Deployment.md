# Database Migrations and Deployment

> **Last Updated**: 2026-08-17 | **Applies to**: v2.29.0+ | **UserSpice Version**: 6.x.x

How schema changes reach production, and the constraints that shape how you
write them.

**Commands and the full workflow live in the repo**, beside the migrations:
**→ [DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md#changing-the-schema--use-phinx)**
**→ [database/migrations/README.md](https://github.com/elan-registry/registry/blob/main/database/migrations/README.md)**
**→ [DEPLOYMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)**

## Migrations, not FIX scripts

Schema changes run at deploy time through Phinx, from the CLI. They do not run
through a web page.

The project used to apply DDL through admin-accessible FIX scripts. That put
`DROP TABLE` behind a browser session, with no guarantee a change had been
applied exactly once. Phinx replaced it: migrations are ordered, tracked in
`phinxlog`, and idempotent by construction. See
[ADR-009](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-009-use-phinx-for-database-schema-migrations.md).

FIX scripts still exist for data repair and one-off maintenance — operations
that are not schema changes. If it alters structure, it is a migration.

## Deployment applies migrations automatically

Pushing to `test` or `prod` triggers a server-side `post-receive` hook that runs
`composer install`, then `phinx migrate`, before the deploy completes.

Two consequences:

- **A failed migration halts the deploy.** Fix the migration and push again.
  Do not patch the database by hand to unblock it — the next deploy will find
  the schema in a state no migration accounts for.
- **`git push prod main` deploys to the live site.** `origin` is GitHub;
  `prod` and `test` are deploy targets. Read the remote name twice.

## Writing a migration that can be rolled back

Use `change()` when Phinx can reverse the operation itself — creating a table,
adding a column or index. Use explicit `up()` and `down()` when it cannot:
`DROP TABLE`, `DROP TRIGGER`, or any data transformation.

Two constraints, both learned from the migration that dropped `car_user`:

**Do all reads before any DDL.** MySQL commits implicitly on DDL. If an
exception is thrown after the first `DROP`, the schema is half-changed and the
transaction cannot roll it back. Gather and validate everything you need first,
then change structure.

**Reconcile drift before dropping.** That migration found two production rows
where `car_user` and `cars.user_id` disagreed about ownership. Dropping the
table without resolving them would have silently picked a winner. A migration
that assumes production data is clean is a migration that has not met
production data.

## Where to go next

| You need | Go to |
| --- | --- |
| Commands, file naming, the workflow | [DATABASE.md — Changing the schema][db] |
| Migration examples and conventions | [database/migrations/README.md][mig] |
| Deploy procedure, remotes, CI | [DEPLOYMENT.md][deploy] |
| The schema itself | [Database Schema and Data Model](Database-Schema-and-Data-Model) |

[db]: https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md#changing-the-schema--use-phinx
[mig]: https://github.com/elan-registry/registry/blob/main/database/migrations/README.md
[deploy]: https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — trimmed to rationale and constraints; commands moved to the repo

**Previous**: [Developer Tools](Developer-Tools) | **Home**: [Home](Home) | **Next**: [Troubleshooting Guide](Troubleshooting-Guide)
