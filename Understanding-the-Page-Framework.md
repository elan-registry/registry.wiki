# Understanding the Page Framework

UserSpice prepares each request for the Registry. It loads the account and
session state, then the application checks access and displays the page.

Access checks apply to pages and actions. A page that does not appear in a
menu can still be reached directly, so the application must enforce access at
the page or endpoint.

## Current request flow

The Registry repository documents the current initialization order, page
access rules, and template behavior in
[PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md).
Read that guide before you change page initialization or access checks.

The Registry's [CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)
lists the project-owned template files. Do not copy page boilerplate or file
paths from this Wiki. They can become out of date when the application changes.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
