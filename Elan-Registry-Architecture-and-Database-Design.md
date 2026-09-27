# Elan Registry Architecture

Elan Registry combines a public car register with account features for car
owners and registry staff. UserSpice provides account and session services.
Registry code provides the car records, ownership workflow, and staff tools.

The main design goal is to keep a car's history useful when the car changes
hands. The application links a car to its current owner and records important
changes.

## Read the current technical guides

The Registry repository owns implementation details. Use these documents for
current information:

- [System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
  describes features, user roles, and known gaps.
- [Database](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
  describes the schema and data rules.
- [Classes](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
  describes application classes.
- [Page Loading Flow](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)
  describes how the application handles a request.
- [Environment](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md)
  describes local and hosted configuration.

Use the Wiki's [installation guide](Registry-Installation) to start from a
new environment. Check the Registry docs before you change code or database
structure.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
