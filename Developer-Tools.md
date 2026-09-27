# Developer Tools

> **Last Updated**: 2026-08-17 | **Applies to**: v2.29.0+ | **UserSpice Version**: 6.x.x

What checks this project runs, and why each one exists.

**The commands themselves live in the repo**, where they change with
`composer.json` and `package.json`:
**→ [CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)** — Quick Start Commands
**→ [CODING_STANDARDS.md](https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md)** — standards and PHPStan hygiene

## The layers, and what each one owns

Quality checks are deliberately non-overlapping. Adding a step that re-covers an
existing layer costs time without adding coverage.

| Layer | Owns |
| --- | --- |
| **PHPStan** | Type errors and static analysis (level 5, baselined) |
| **`check-coding-standards.php`** | Project rules: security patterns, type hints, PHPDoc presence |
| **ESLint** | JavaScript style and static checks |
| **CodeQL / Semgrep** | Known vulnerability patterns — SQL concatenation, XSS sinks |
| **`check-docs.php`** | Documentation rot: dead links, stale indexes, dropped tables, removed symbols |
| **PHPUnit** | Behavior — unit (mocked), integration (real DB), regression |
| **Playwright** | Browser behavior, local and against deployed environments |

Each review agent under `.claude/agents/` documents its scope. Read those
scopes before you add another agent.

## The baseline is debt, not permission

PHPStan uses a baseline to suppress known errors. This lets the project run the
check while it addresses those errors. **Treat each error PHPStan reports in a
file you changed as new.**

Run PHPStan on each file you change. Fix each reported error and update the
baseline. `reportUnmatchedIgnoredErrors` makes CI reject baseline entries that
no longer match reported errors. This keeps the list of known errors current.

## Pre-commit hooks

`./scripts/setup-git-hooks.sh` installs hooks that run the standards check and
PHPStan against staged files. Run it once per clone.

`--no-verify` bypasses these hooks. Use it only for emergencies. Otherwise, CI
will run the checks later and report the failure there.

## Testing tiers

Three tiers exist so that the fast one can run constantly:

- **Unit** — mocked, no database, seconds. Run these while working.
- **Integration** — real database. Run before pushing.
- **Playwright** — real browser. Run when touching pages or navigation.

When you add, move, or rename a page, update its test **in the same change**.
A test that points to a moved page can check a 404 and still pass.

## Where to go next

| You need | Go to |
| --- | --- |
| The actual commands | [CLAUDE.md][claude] — Quick Start Commands |
| Standards, PHPStan hygiene, security rules | [CODING_STANDARDS.md][cs] |
| Test tiers and DB conventions in detail | [TESTING.md][testing] |
| Deployment and CI behavior | [DEPLOYMENT.md][deploy] |

[claude]: https://github.com/elan-registry/registry/blob/main/CLAUDE.md
[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[testing]: https://github.com/elan-registry/registry/blob/main/docs/testing/TESTING.md
[deploy]: https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — explains the purpose of each quality check. See the repository for commands.

**Previous**: [Development Workflow](Development-Workflow) | **Home**: [Home](Home) | **Next**: [Database Migrations and Deployment](Database-Migrations-and-Deployment)
