# Page Manager

UserSpice Page Manager links application pages to access rules. Administrators
can use it to review page permissions and page registration.

## Access rules

A page can be public or restricted. A restricted page requires an authenticated
user with the required permission. The page code must also enforce access
rules. Page registration alone does not replace checks in the application.

## Elan Registry guidance

The Registry has several user roles and access rules. Check the current
permission model before you change page access. See the Registry's
[System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
and [Page Loading Flow](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md).

Page paths, permission checks, and page registration details can change when
the code changes. The Registry repository is the source for those details.
See its [development documentation](https://github.com/elan-registry/registry/tree/main/docs/development).

## Before you change access

1. Identify who must access the page.
2. Check the current permission model in the Registry documentation.
3. Review the page code and its access checks.
4. Update the Registry code and documentation together.

Do not copy page paths or code examples from old Wiki pages. Check the current
Registry source first.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed

**Previous**: [UserSpice Admin Dashboard](UserSpice-Admin-Dashboard) | **Home**: [Home](Home) | **Next**: [Navigation and Menus](Navigation-and-Menus)
