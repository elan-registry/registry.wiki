# Database Schema and Data Model

The registry stores car records and the people who manage them. A car record
keeps its history when ownership changes. This lets the registry preserve the
record of a car over time.

The application also copies selected owner details onto car records. This
supports registry tasks that need both car and owner information. The copies
must stay consistent with the owner's profile.

The Registry repository owns the current schema, field names, relationships,
and update rules. See its
[DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
before you query or change the database. See the
[System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
for the domain model and its limits.

## Change the data model

Update the Registry schema and its documentation together. Use the current
migration guidance in
[DEPLOYMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md).

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
