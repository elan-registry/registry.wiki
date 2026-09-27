# UserSpice Integration and Access Control

UserSpice provides account and session services. Elan Registry uses these
services and adds access rules for registry tasks.

## Users and registry roles

An account identifies a person who can sign in. A registry role determines
which registry tasks that person can perform. Read the Registry's
[System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
for the current roles, permissions, and access limits.

## Page access

A menu helps users find pages. A menu does not control direct access to a page.
The application must enforce access when it receives a request.

The Registry's [Page Loading Flow](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)
describes current access checks. Its [CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)
describes current UserSpice integration rules. Use those sources before you
change authentication, permissions, or navigation.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
