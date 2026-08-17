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

Each of the review agents under `.claude/agents/` documents its own scope of
overlap; check that before adding another.

## The baseline is debt, not permission

PHPStan runs against a baseline that suppresses pre-existing errors. That makes
the check usable on a codebase this age, but it means **anything PHPStan reports
on a file you touched is new** — you introduced it.

The rule is fix-when-you-touch-it: run PHPStan on the file you changed, clear
everything it reports, and regenerate the baseline. `reportUnmatchedIgnoredErrors`
makes CI reject stale baseline entries once they are fixed, so the debt only
shrinks.

## Pre-commit hooks

`./scripts/setup-git-hooks.sh` installs hooks that run the standards check and
PHPStan against staged files. Run it once per clone.

`--no-verify` bypasses them. It exists for genuine emergencies; using it
routinely just moves the failure to CI, where it costs more.

## Testing tiers

Three tiers exist so that the fast one can run constantly:

- **Unit** — mocked, no database, seconds. Run these while working.
- **Integration** — real database. Run before pushing.
- **Playwright** — real browser. Run when touching pages or navigation.

When you add, move, or rename a page, update its test **in the same change**. A
test pointing at a moved page silently asserts against a 404 and keeps passing.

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
**Content-Review-Status**: Reviewed — trimmed to rationale; command reference moved to the repo

**Previous**: [Development Patterns](Development-Patterns) | **Home**: [Home](Home) | **Next**: [Database Migrations and Deployment](Database-Migrations-and-Deployment)
