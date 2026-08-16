# Static Analysis & Type Safety Tools

## Overview

This document describes the static analysis and type safety tools available
for the Elan Registry codebase to catch type errors and bugs before runtime.

## Optional Developer Plugins

Not required for a working install — install these the same way as the
required plugins (Admin → Plugin Manager) if you want them:

| Plugin | Purpose |
| --- | --- |
| **db_explainer** | DB-introspection tool for exploring schema/queries from the admin panel |
| **ai_prompts** | Claude Code context prompts — the project's custom prompts under `usersc/plugins/ai_prompts/custom_prompts/` are tracked in the repository |

## Tools Available

### 1. Pre-commit Quality Checks (Automatic)

**Location:** `.githooks/pre-commit` (uses `scripts/check-coding-standards.php`)

**What it does:**

- Automatically runs on every `git commit`
- Checks PHP coding standards including new database type casting rules
- Validates markdown documentation
- Runs fast unit tests for critical files
- **New:** Detects database values passed to strict-typed functions without casts

**Database Type Casting Detection:**

The pre-commit hook now warns about potential type casting issues:

```php
// ✅ PASS - Explicit cast
$manager = new BackupManager($db, $dir, (int)$user->data()->id);

// ⚠️  WARN - Missing cast in strict mode
$manager = new BackupManager($db, $dir, $user->data()->id);
//Warning: Database ID value may need explicit (int) cast in strict mode
```

**Patterns detected:**

1. `$user->data()->id` without `(int)` cast
2. `$row->user_id` without `(int)` cast
3. `$result->first()->id` without type cast

**Setup:**

```bash
./scripts/setup-git-hooks.sh
```

**Bypass (not recommended):**

```bash
git commit --no-verify
```

### 2. Manual Coding Standards Check

**Usage:**

```bash
# Check entire directory
php scripts/check-coding-standards.php app/

# Check specific area
php scripts/check-coding-standards.php app/admin/includes/classes/

# Check staged files only (pre-commit mode)
php scripts/check-coding-standards.php . --staged
```

**Example output:**

```text
🔍 Checking coding standards in: app/admin/includes/classes/
===================================================

....

=============================================================
📊 CODING STANDARDS CHECK RESULTS
=============================================================
Files checked: 4
Errors: 0
Warnings: 2

⚠️  WARNINGS (should consider fixing):
-----------------------------------------------------------
• app/admin/includes/system/backup-operations.php:35:
  Database ID value may need explicit (int) cast in strict mode
• app/admin/includes/system/schema-operations.php:34:
  Database query result may need explicit type cast in strict mode
  (int/float/bool)
```

### 3. PHPStan Static Analysis

PHPStan is a powerful static analysis tool that catches type errors,
undefined methods, and other bugs without running the code. It runs
automatically via `composer check:php` and the pre-commit hook.

**Configuration:** `phpstan.neon` (already configured)

**Usage:**

```bash
# Analyze all configured paths
vendor/bin/phpstan analyse

# Analyze specific directory
vendor/bin/phpstan analyse app/admin/

# Analyze specific file
vendor/bin/phpstan analyse app/admin/includes/classes/BackupManager.php

# Higher strictness level (0-9)
vendor/bin/phpstan analyse --level=6 app/classes/

# Generate baseline (ignore existing errors)
vendor/bin/phpstan analyse --generate-baseline
```

**PHPStan Baseline (`phpstan-baseline.neon`):** Tracks pre-existing PHPStan errors as accepted technical debt. The `reportUnmatchedIgnoredErrors: true` setting in `phpstan.neon` ensures stale baseline entries fail CI once the underlying errors are fixed. When you fix all PHPStan errors in a file you've touched, regenerate the baseline with `composer phpstan:baseline` to remove the now-fixed suppressions.

**Example output:**

```text
------ ---------------------------------------------------------------------------
 Line   app/admin/includes/classes/BackupManager.php
------ ---------------------------------------------------------------------------
 50     Parameter #3 $userId of class BackupManager constructor expects
        int|null, string given.
------ ---------------------------------------------------------------------------
```

**Level Guide:**

- **Level 0-2:** Basic checks (undefined variables, unknown classes)
- **Level 3-5:** Type checking (our current configuration)
- **Level 6-7:** Strict type checking (recommended for new code)
- **Level 8-9:** Extreme strictness (nullable types, dead code)

**Continuous Integration:**

Add to CI pipeline:

```yaml
# .github/workflows/tests.yml
- name: PHPStan Static Analysis
  run: vendor/bin/phpstan analyse --error-format=github
```

## Type Casting Best Practices

### Database Values with Strict Types

**The Problem:**

```php
// In PHP 8.3.14 (dev): Returns int
// In PHP 8.2.29 (test): Returns string
$userId = $user->data()->id;

// With declare(strict_types=1):
function __construct($db, $settings, ?int $userId = null) { }

// TypeError: Argument #3 must be of type ?int, string given
```

**The Solution:**

```php
// ✅ Always cast database values explicitly
$userId = (int)$user->data()->id;
$carId = (int)$row->car_id;
$count = (int)$result->first()->total;
$isActive = (bool)$row->active;
$price = (float)$row->price;
```

**Why this happens:**

- PDO/mysqli return values as strings by default
- PHP 8.1+ changed this behavior in some configurations
- Environment differences (dev vs test vs prod)
- `declare(strict_types=1)` enforces strict type checking

**Prevention:**

1. Pre-commit hooks warn about missing casts
2. PHPStan detects type mismatches
3. Coding standards document the pattern

## Testing Strategy

### 1. Local Development

**Before committing:**

```bash
# Run full check (phpcs + PHPStan) — same as what pre-commit hook runs
composer check:php

# Or run the custom coding standards checker manually
php scripts/check-coding-standards.php app/admin/
```

### 2. Continuous Integration

**GitHub Actions workflow:**

```yaml
- name: PHP Coding Standards + PHPStan
  run: composer check:php
```

### 3. Code Review

Reviewers should watch for:

- Database values without type casts in strict-typed code
- Missing `declare(strict_types=1)` in new files
- Functions without return types
- PHPStan errors in CI

## Troubleshooting

### Pre-commit hook not running

```bash
# Re-run setup
./scripts/setup-git-hooks.sh

# Verify hook is installed
cat .git/config | grep hooksPath
# Should show: hooksPath = .githooks
```

### Too many warnings

**Option 1:** Fix gradually

```bash
# Fix one directory at a time
php scripts/check-coding-standards.php app/admin/includes/classes/
```

**Option 2:** Use PHPStan baseline

```bash
vendor/bin/phpstan analyse --generate-baseline
# Creates phpstan-baseline.neon with existing errors
```

### False positives

**Pre-commit warnings are just warnings**, not errors. You can commit
with warnings:

```bash
git commit -m "Message"  # Will warn but allow commit
```

**PHPStan false positives:** Add to `ignoreErrors` in `phpstan.neon`:

```neon
parameters:
    ignoreErrors:
        - '#specific error message#'
```

## References

- **Coding Standards:** `/docs/development/CODING_STANDARDS.md`
- **Strict Type Strategy:** `/docs/development/STRICT_TYPE_HANDLING.md`
- **PHPStan Documentation:** <https://phpstan.org/>
- **PHP Type System:**
  <https://www.php.net/manual/en/language.types.declarations.php>

## All Available Development Commands

### PHP Quality & Testing

```bash
# Check entire PHP codebase
composer check:php              # PHP coding standards (phpcs) + PHPStan analysis
composer check                  # Full check: PHP standards + PHPStan + ESLint

# Run tests
composer test:quick             # Unit tests only (<30s)
composer test:medium            # Unit + Integration (<2min)
composer test:full              # All PHP tests
composer test:coverage          # Coverage report

# Database migrations
composer migrate                # Apply all pending migrations
composer migrate:status         # Show pending and applied migrations
composer migrate:dry-run        # Preview what would be applied
composer migrate:rollback       # Roll back most recent migration
vendor/bin/phinx create MyMigrationName  # Create new migration (auto-named with timestamp)

# PHPStan analysis
vendor/bin/phpstan analyse      # Analyze all configured paths
vendor/bin/phpstan analyse <file>  # Check specific file
composer phpstan:baseline       # Regenerate baseline after fixing errors
```

### JavaScript & CSS

```bash
# Build (minify first-party assets)
npm run build                   # Minify app/assets/js/, app/assets/css/, app/admin/assets/

# Linting
npm run lint                    # ESLint for JavaScript
npm run lint:fix                # ESLint with auto-fix
```

### Playwright Browser Tests (requires MAMP at localhost:9999)

```bash
# Setup (one time)
npm run playwright:install      # Install browsers

# Run tests
npm run playwright:test         # All local Playwright tests
npm run playwright:security     # Security tests
npm run playwright:maps         # Maps & charts tests
npm run playwright:csp          # CSP validation tests

# E2E tests (against deployed environments)
npm run test:e2e                # All E2E tests against elanregistry.org
npm run test:e2e:test           # All E2E tests against test.elanregistry.org
```

### Git Hooks

```bash
./scripts/setup-git-hooks.sh    # Install pre-commit quality checks (run once per developer)
```

## Quick Reference Card

```bash
# Setup (one time)
./scripts/setup-git-hooks.sh

# Manual checks (phpcs + PHPStan)
composer check:php

# Or run the custom standards checker only
php scripts/check-coding-standards.php app/

# Commit (pre-commit hook runs automatically)
git commit -m "Message"

# Bypass (emergency only)
git commit --no-verify
```

---

**Last Updated**: 2026-08-16
**Applies to Versions**: v2.26.2+
**Content-Review-Status**: Needs Review

**Previous**: [Development-Patterns](Development-Patterns) | **Home**: [Home](Home) | **Next**: [Quick-Reference](Quick-Reference)
