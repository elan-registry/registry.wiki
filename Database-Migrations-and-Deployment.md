# Database Migrations and Deployment

<!-- Last Updated: 2026-07-13 -->

## Overview

The Elan Registry uses [Phinx](https://phinx.org) for database schema migrations. Introduced in v2.26.0, migrations automate structural schema changes and replace one-time FIX scripts for this purpose. Migrations are automatically applied on deployment via the server-side post-receive hook — when you push to `prod` or `test`, the schema migrations run before the deployment completes.

**Key Principle**: Migrations handle schema changes (structural); FIX scripts handle data repairs (semantic).

---

## Migration Commands

Composer provides convenient wrappers around the Phinx CLI. All commands run against the database configured in `.env` (or via `DB_*` environment variables for CI).

### Apply Pending Migrations

```bash
composer migrate
```

Runs all migrations from `database/migrations/` that are not yet recorded in the `phinxlog` table. Safe to run multiple times — Phinx skips already-applied migrations.

### View Migration Status

```bash
composer migrate:status
```

Shows all migration files and their status (applied or pending). Queries the `phinxlog` table to determine which migrations have run. Use this before deploying to verify which migrations will execute.

### Preview Migrations (Dry Run)

```bash
composer migrate:dry-run
```

Simulates the migration without committing changes to the database. Useful for testing complex migrations locally before pushing. MySQL transactions are used where possible, so dry-run is truly non-destructive.

### Roll Back Most Recent Migration

```bash
composer migrate:rollback
```

Reverts the most recent migration by executing its `down()` method. Removes the corresponding entry from `phinxlog`. Use only during local development or when a migration requires a fix before deploying.

### Raw Phinx Command (Create New Migration)

```bash
vendor/bin/phinx create MigrationName
```

Creates a new migration file in `database/migrations/` with the standard skeleton. See [Creating a Migration](#creating-a-migration) for details.

---

## Creating a Migration

### Step 1: Generate the Skeleton

```bash
vendor/bin/phinx create AddApiTokenColumnToUsers
```

Phinx creates a file like `database/migrations/20260713152345_add_api_token_column_to_users.php` with:

- Timestamp prefix (YYYYMMDDhhmmss) for ordering
- Class name derived from your argument (PascalCase, converted from snake_case)
- Empty `up()` and `down()` methods (or a single `change()` method)

### Step 2: Write the Migration Logic

Migrations extend `Phinx\Migration\AbstractMigration` and implement either:

- **`change()`** — for reversible operations (add column, add index, rename table)
- **`up()` and `down()`** — for irreversible operations (drop table, drop column, complex transforms)

#### Example: Simple Column Addition (using `change()`)

```php
<?php

declare(strict_types=1);

use Phinx\Migration\AbstractMigration;

final class AddApiTokenColumnToUsers extends AbstractMigration
{
    public function change(): void
    {
        $this->table('users')
             ->addColumn('api_token', 'string', [
                 'limit'   => 64,
                 'null'    => true,
                 'comment' => 'Bearer token for API authentication',
             ])
             ->update();
    }
}
```

#### Example: Complex Migration (using `up()` and `down()`)

When Phinx cannot automatically reverse an operation (e.g., dropping a column, or data transformations), use explicit `up()` and `down()` methods:

```php
<?php

declare(strict_types=1);

use Phinx\Migration\AbstractMigration;

final class DropLegacyLogsTable extends AbstractMigration
{
    public function up(): void
    {
        $this->execute("DROP TABLE IF EXISTS legacy_logs");
    }

    public function down(): void
    {
        // Recreate the table structurally (values are not restored)
        $this->execute(
            "CREATE TABLE legacy_logs (
                id INT PRIMARY KEY AUTO_INCREMENT,
                entry TEXT,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )"
        );
    }
}
```

### Step 3: Test Locally

```bash
composer migrate:dry-run     # Preview the changes
composer migrate             # Apply the migration
composer migrate:status      # Verify it was recorded
```

### Naming Convention

Migration files use the format: `YYYYMMDDHHMMSS_PascalCaseClassName.php`

Phinx generates the timestamp automatically when you run `vendor/bin/phinx create`. The class name is converted from your argument:

- Input: `add_api_token_column`
- Class name: `AddApiTokenColumn`
- File: `20260713152345_add_api_token_column.php`

---

## When to Use Migrations vs. FIX Scripts

| Scenario | Use Migrations | Use FIX Scripts |
| --- | --- | --- |
| Add/drop column | ✅ Yes | ❌ No |
| Add/drop table | ✅ Yes | ❌ No |
| Create/drop index | ✅ Yes | ❌ No |
| Modify column type | ✅ Yes | ❌ No |
| Change default value | ✅ Yes | ❌ No |
| Change engine/charset | ✅ Yes | ❌ No |
| Data repair (fix inconsistent values) | ❌ No | ✅ Yes |
| Backfill a new column | ❌ No | ✅ Yes |
| Re-assign ownership | ❌ No | ✅ Yes |
| Deduplicate rows | ❌ No | ✅ Yes |
| One-time data transformation | ❌ No | ✅ Yes |

**The Rule**: **Structural changes (schema) = migration; semantic/data changes = FIX script.**

Migrations must be idempotent and reversible (via `up()` and `down()`). FIX scripts are one-time data repairs that live in `app/admin/scripts/fix/`.

---

## Migration File Structure

All migrations must:

1. Declare `strict_types=1` at the top
2. Extend `Phinx\Migration\AbstractMigration`
3. Use the class name final
4. Implement either `change()` OR both `up()` and `down()`

### Key Methods Available

**Table Operations:**

```php
$table = $this->table('cars')
             ->addColumn('api_key', 'string', ['limit' => 64])
             ->addIndex('api_key')
             ->update();

$this->table('cars')->removeColumn('legacy_field')->update();
$this->table('cars')->renameColumn('old_name', 'new_name')->update();
$this->table('cars')->changeColumn('year', 'smallinteger', ['signed' => false])->update();
```

**Raw SQL (when table API is insufficient):**

```php
$this->execute("ALTER TABLE cars ADD CONSTRAINT fk_owner FOREIGN KEY (user_id) REFERENCES users(id)");
$this->execute("CREATE TRIGGER cars_insert AFTER INSERT ON cars FOR EACH ROW BEGIN ... END");
```

**Data Queries (read-only, before DDL):**

```php
$rows = $this->fetchAll("SELECT id, name FROM cars WHERE deprecated = 1");
$count = $this->fetchRow("SELECT COUNT(*) as n FROM cars");
```

**Conditions (idempotent migrations):**

```php
if ($this->table('cars')->hasColumn('api_key')) {
    $this->table('cars')->removeColumn('api_key')->update();
}
```

---

## The phinxlog Table

Phinx automatically creates and maintains a `phinxlog` table to track applied migrations.

### Table Structure

| Column | Type | Purpose |
| --- | --- | --- |
| `version` | BIGINT | Migration timestamp (e.g., 20260713152345) |
| `migration_name` | VARCHAR(255) | Migration class name (e.g., AddApiTokenColumnToUsers) |
| `migration_time` | DATETIME | When the migration was applied |

### Important Notes

- **Do not modify manually** — Phinx expects it to be accurate
- **Use `composer migrate:status`** to inspect it safely
- **Rollback management** — `composer migrate:rollback` removes entries from `phinxlog` when you revert
- **CI environments** — If a migration fails in CI, `phinxlog` may have a partial entry; fix the migration and redeploy (Phinx will retry)

---

## Automated Deployment (Post-Receive Hook)

When you push to `prod` or `test`, the server-side post-receive hook automatically applies pending migrations. This ensures the database schema matches the deployed code.

### Deployment Sequence

The hook at `scripts/server-hooks/post-receive` follows this sequence:

1. **Checkout pushed commit** — git checkout the exact commit that was pushed
2. **Generate VERSION file** — writes the latest version tag into `VERSION`
3. **Install Composer dependencies** — `composer install --no-dev --optimize-autoloader`
4. **Run pending migrations** — `php vendor/bin/phinx migrate -e default`
5. **Self-update hook** — copies itself from the deployed code to the bare repo's hooks/
6. **Clean up dev files** — removes files listed in `.deployignore` (tests, docs, CLAUDE.md, etc.)

### When Migrations Run

- **On every branch push** to `prod` or `test` remotes
- **Automatically** — no manual intervention required
- **Before cleanup** — migrations have access to full source tree and dependencies
- **On all environments** — both test and production run migrations with the same logic

### What Happens on Migration Failure

If a migration fails during deployment:

1. **Deployment halts** — the hook exits with status 1
2. **Code is deployed** — the git checkout succeeded, so new code is live
3. **Schema is NOT migrated** — the failed migration stops execution; subsequent migrations do not run
4. **Site may error** — if the new code expects the migrated schema, the site will show errors until the schema is fixed
5. **How to recover** — fix the migration and push again (the hook will re-attempt)

### Example Failure Scenario

```bash
# You push code with a migration that drops a column referenced by a trigger
git push prod main

# Server output:
# ERROR: Migration failed — deployment halted. New code is deployed; schema is NOT migrated.
#        Check for site errors immediately. Fix the migration and redeploy.

# Fix the migration locally, test it, then push again
composer migrate:rollback
# ... edit migration ...
composer migrate:dry-run
composer migrate
git commit -m "fix: migration should drop trigger before column"
git push prod main
```

### .deployignore

The `.deployignore` file lists dev-only files that are removed during deployment:

```text
# Version control & CI
.github/
.gitignore

# Development documentation (not served to users)
docs/development/
docs/testing/
docs/releases/

# Tests & scripts
tests/
scripts/

# Composer & Node (dependencies already installed)
composer.json
composer.lock
package.json
package-lock.json

# Databases (migrations run automatically, files not needed on server)
database/

# Development config
CLAUDE.md
phpstan.neon
playwright.config.js
```

Files listed in `.deployignore` are deleted **after** migrations run, so migrations can still access the full source tree.

---

## Deployment Failure Recovery

### Scenario 1: Migration Fails Due to Data Integrity Issue

```bash
# Push to prod
git push prod main

# Hook output:
# ERROR: Migration failed — deployment halted.

# Check what the migration tried to do
# Edit the migration to add data guards or fix the issue
vim database/migrations/20260713_your_migration.php

# Test locally against a copy of production data
composer migrate:dry-run
composer migrate

# Commit and redeploy
git add database/migrations/20260713_your_migration.php
git commit -m "fix: migration now handles edge case X"
git push prod main
```

### Scenario 2: Migration Passes Locally But Fails on Server

```bash
# The server's data differs from your local dev database
# Causes: production state, different MySQL versions, concurrent updates

# Fix:
# 1. Make the migration idempotent (use IF EXISTS, check column existence)
# 2. Add data guards (verify assumptions before making changes)
# 3. Test locally with a production data dump if possible

# Example idempotent migration:
if ($this->table('cars')->hasColumn('legacy_field')) {
    $this->table('cars')->removeColumn('legacy_field')->update();
}
```

### Scenario 3: Rolled Back Code + Rolled Back Schema

If you need to revert a deployment:

```bash
# Revert to previous commit
git reset --hard HEAD~1
git push prod main --force

# The post-receive hook will run migrations again from the new HEAD
# If you included a rollback migration, it will undo the previous schema
# Otherwise, the schema remains at its current state (manual cleanup may be needed)
```

---

## Mermaid Diagrams

### Migration Lifecycle

```mermaid
flowchart LR
    A["Create migration<br/>vendor/bin/phinx create"] --> B["Edit migration file<br/>database/migrations/TIMESTAMP_ClassName.php"]
    B --> C["Test locally<br/>composer migrate:dry-run"]
    C --> D["Apply<br/>composer migrate"]
    D --> E["Record in phinxlog<br/>(automatic)"]
    E --> F["Commit & push to Git<br/>git push origin/main"]
    F --> G["Server post-receive hook triggered"]
    G --> H["Auto-apply on deploy<br/>php vendor/bin/phinx migrate"]
    H --> I["Deployment complete"]
```

### Server-Side Deployment Flow

```mermaid
flowchart TD
    A["git push prod main<br/>(or git push test main)"] --> B["Post-receive hook invoked"]
    B --> C["Checkout pushed commit<br/>git checkout COMMIT"]
    C --> D["Generate VERSION file<br/>from latest tag"]
    D --> E["composer install --no-dev"]
    E --> F["php vendor/bin/phinx migrate"]
    F --> G{Migration<br/>succeeded?}
    G -->|Yes| H["Self-update hook<br/>from deployed code"]
    H --> I["Remove dev files<br/>per .deployignore"]
    I --> J["Deployment complete"]
    G -->|No| K["Halt deployment<br/>Report error"]
    K --> L["Code is deployed<br/>Schema is NOT changed"]
    L --> M["Fix migration,<br/>redeploy"]
```

---

## Best Practices

### 1. Make Migrations Idempotent

Always check if a migration has already been applied:

```php
public function up(): void
{
    if (!$this->table('cars')->hasColumn('api_key')) {
        $this->table('cars')->addColumn('api_key', 'string', ['limit' => 64])->update();
    }
}
```

### 2. Test Complex Migrations Locally

Use `composer migrate:dry-run` to preview changes before pushing:

```bash
composer migrate:dry-run
# Review output for any errors
composer migrate
# Actually apply it
```

### 3. Document Non-Obvious Decisions

Use comments in your migration to explain **why** you're doing something:

```php
public function up(): void
{
    // cars.year was varchar(4) but a few rows had invalid dates ('1999-06-00').
    // We normalize empty strings to NULL first, then convert to SMALLINT UNSIGNED.
    // This is why we use up()/down() instead of change() — the transformation
    // is not auto-reversible by Phinx.
    $this->execute("UPDATE cars SET year = NULL WHERE year = '' OR year = '0'");
    $this->table('cars')->changeColumn('year', 'smallinteger', ['signed' => false])->update();
}
```

### 4. Read Before Write

Always query the database for existing state before making DDL changes:

```php
// ✅ Good — check before removing
if ($this->table('cars')->hasColumn('legacy_field')) {
    $this->table('cars')->removeColumn('legacy_field')->update();
}

// ❌ Bad — assumes column exists
$this->table('cars')->removeColumn('legacy_field')->update();
```

### 5. Separate Data Transforms from Schema Changes

If you need to transform data as part of a migration, do all queries before any DDL:

```php
public function up(): void
{
    // Step 1: All reads first
    $orphaned = $this->fetchAll("SELECT id FROM cars WHERE user_id NOT IN (SELECT id FROM users)");
    
    // Step 2: Data changes (no DDL yet)
    foreach ($orphaned as $car) {
        $this->execute("UPDATE cars SET user_id = NULL WHERE id = {$car['id']}");
    }
    
    // Step 3: Schema changes (DDL commits the transaction)
    $this->table('cars')->addColumn('verified', 'boolean', ['default' => false])->update();
}
```

### 6. Keep Migrations Small

One migration per logical change. Easier to debug and easier to roll back if needed.

---

## Related Documentation

- **Phinx Official Docs**: <https://phinx.org>
- **Project Database Schema**: See [GitHub Wiki: Architecture and Database Design](https://github.com/elan-registry/registry/wiki/Elan-Registry-Architecture-and-Database-Design)
- **Deployment Procedures**: See [DEPLOYMENT.md](../development/DEPLOYMENT.md) in the main repo
- **FIX Scripts**: See `app/admin/scripts/fix/` for data repair examples
