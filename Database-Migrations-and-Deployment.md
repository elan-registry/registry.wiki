# Database Migrations and Deployment

Database changes must reach each environment in a controlled way. The Registry
uses migrations for schema changes and a deployment process to apply them.

## Keep schema changes reviewable

A migration must account for existing data and support the required recovery
path. Review the data before you change its structure. Do not assume that
production data matches a development database.

The Registry repository owns the migration commands, naming rules, rollback
behavior, and deployment process. See its [Database guide](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md),
[Deployment guide](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md),
and [migration guide](https://github.com/elan-registry/registry/blob/main/database/migrations/README.md)
before you change the schema or deploy a migration.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
