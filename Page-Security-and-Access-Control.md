# Page Security and Access Control

> **This page has been trimmed.** It substantially duplicated
> [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control)
> — same `securePage()`/`hasPerm()` model, same permission levels — and its
> remaining content (CSRF, input validation, XSS, audit logging) is generic
> secure-coding practice already enforced and documented in the repo, not
> UserSpice-specific concept. Restating it here meant two places could drift
> from what the code actually does; this page was the older of the two
> (2026-02-02 vs. 2026-07-01) and had already fallen behind.

**Where each section went:**

| This page covered | Now maintained in |
| --- | --- |
| `securePage()`/`hasPerm()` signatures and permission levels | [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control), [USERSPICE_FUNCTIONS.md][usf] |
| CSRF token generation/validation | [CODING_STANDARDS.md][cs] |
| Input validation, prepared statements, XSS escaping | [CODING_STANDARDS.md][cs] |
| Audit logging (`logger()`, `LogCategories`) | [ERROR_HANDLING.md][eh] |

## What was genuinely worth keeping

Two ideas here were concept-level, not reference detail, and belong on the
wiki:

**Permissions are not hierarchical.** A common mistake is to read permission
levels as a ladder — Administrator including everything User can do, plus
more. They are not: each level is an independent set of capabilities that a
page or feature checks for explicitly. An Editor might be able to verify
cars but not delete them; an Administrator does not automatically inherit
every capability a lower-numbered level has, because there is no ordering to
inherit from. See
[UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control)
for the current level table and what `isRegistryAdmin()` actually checks.

**The master account (user ID 1) bypasses permission checks entirely.** This
is UserSpice framework behavior, not an ElanRegistry customization — it
exists for emergency access when the normal permission system would
otherwise lock everyone out. Protect this account carefully: if compromised,
the entire permission model is moot.

[usf]: https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md
[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[eh]: https://github.com/elan-registry/registry/blob/main/docs/development/ERROR_HANDLING.md

---

**Last Updated**: 2026-09-05
**Applies to Versions**: v2.30.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — trimmed to two concept sections not covered elsewhere; the rest was redundant with UserSpice Integration and Access Control and repo docs

**Previous**: [Understanding the Page Framework](Understanding-the-Page-Framework) | **Home**: [Home](Home) | **Next**: [Customization-and-Integration-Patterns](Customization-and-Integration-Patterns)
