# Development Patterns

> **This page has been retired.** It duplicated four repo documents nearly
> heading-for-heading — coding standards, UI standards, email templates, and the
> CSP decision record — and had drifted from all of them (it still cited
> Bootstrap 5.3.3; the project is on 5.3.8).
>
> Standards belong where they are enforced. The repo versions are checked by
> PHPStan, phpcs, and CI; a second copy here could only ever fall behind.

**Where each section went:**

| This page covered | Now maintained in |
| --- | --- |
| PHP 8+ requirements, type safety, file organization | [CODING_STANDARDS.md][cs] |
| UI components, color tokens, card hierarchy, message handling | [UI_STANDARDS.md][ui] |
| Email template standards | [EMAIL_SYSTEM.md][email] |
| Security headers and CSP | [ADR-007][adr7] |
| Git hooks and quality gates | [DEPLOYMENT.md][deploy] |
| Static analysis tooling | [Developer Tools](Developer-Tools) |

For the milestone lifecycle and slash commands, see
[Development Workflow](Development-Workflow) for the narrative and
[CLAUDE.md][claude] for the current command list — the commands change with
`.claude/commands/`, so the repo copy is authoritative.

[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[ui]: https://github.com/elan-registry/registry/blob/main/docs/development/UI_STANDARDS.md
[email]: https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md
[adr7]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-007-implement-content-security-policy-and-security-headers.md
[deploy]: https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md
[claude]: https://github.com/elan-registry/registry/blob/main/CLAUDE.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — retired, redirects to the repo

**Previous**: [Customization and Integration Patterns](Customization-and-Integration-Patterns) | **Home**: [Home](Home) | **Next**: [Developer Tools](Developer-Tools)
