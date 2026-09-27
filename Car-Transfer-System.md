# Car Transfer System

When a car changes hands, the new owner asks the Registry to transfer the
existing record. The new owner must not create a duplicate record. This keeps
the car's history together.

Registry staff review each request. The current owner receives a notice but
does not approve the transfer. Staff can approve or deny the request. An
approved transfer changes the car's current owner and preserves its history.

## Current behavior

The Registry's
[System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
describes the current user flow. The Registry's
[ADR-008](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-008-implement-self-service-car-ownership-transfer-workflow.md)
records the design decision.

Request statuses, expiry rules, database fields, access checks, and email
behavior are implementation details. See the Registry's
[Database](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
and [Classes](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
guides for current details.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
