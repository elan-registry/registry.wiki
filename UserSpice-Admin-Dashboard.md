# UserSpice Admin Dashboard

UserSpice provides tools to manage the application. The exact tools and page
layout can change between UserSpice versions.

## Elan Registry administration

Elan Registry has separate roles for owners, editors, and administrators.
Each role has different access. Read the Registry's
[System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
for the current role model and access limits.

The Registry also has custom pages for registry tasks. Do not assume that a
UserSpice dashboard tool controls access to every Registry page. Read the
Registry's [Page Loading Flow](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)
before you change access rules. Read its [deployment guide](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)
before you change deployment settings.

## Navigation and page access

A menu can help users find pages. A menu does not secure a page. The page must
also enforce its own access rules.

Page paths, permission settings, menu configuration, and admin tools can
change. Check the Registry documentation and current source before you change
them.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed

**Previous**: [Customization and Integration Patterns](Customization-and-Integration-Patterns) | **Home**: [Home](Home) | **Next**: [Page-Manager](Page-Manager)
