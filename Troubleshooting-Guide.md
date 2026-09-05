# Troubleshooting Guide

This page contains solutions to common problems developers encounter when working with Elan Registry and UserSpice.

## Installation & Setup Issues

### Environment Variables Not Loading

**Symptom**: "getenv() returns false" or database connection fails immediately after setup.

**Causes**:

- `.env` file missing or unreadable
- File permissions incorrect (not 600)
- Incorrect file location
- Credentials in `.env` are wrong

**Solutions**:

1. Verify file exists:

   ```bash
   ls -la .env
   ```

2. Check file permissions (should be 600, showing `-rw-------`):

   ```bash
   ls -la .env
   chmod 600 .env
   ```

3. Verify file ownership (should be web server user):

   ```bash
   chown www-data:www-data .env  # Linux
   chown _www:_www .env           # macOS
   ```

4. Test if environment loads:

   ```php
   <?php
   require_once 'users/init.php';
   if (getenv('DB_HOST') === false) {
       error_log('Environment variables not loaded');
   } else {
       error_log('Database host: ' . getenv('DB_HOST'));
   }
   ?>
   ```

5. Verify phpdotenv is installed:

   ```bash
   composer install
   ```

**Note**: `phpdotenv` v5 populates `$_ENV` (not `getenv()`) — see
[ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md#code-usage):

```php
// Check if variables loaded
if (empty($_ENV['DB_HOST'])) {
    error_log('Environment variables not loaded');
}
```

---

### Database Connection Fails

**Symptom**: "SQLSTATE[HY000]: General error" or "Unknown MySQL server host".

**Causes**:

- Incorrect database credentials
- Database server not running
- Database user doesn't have sufficient permissions
- Network connectivity issue (if remote database)

**Solutions**:

1. Verify credentials in environment:

   ```php
   <?php
   require_once 'users/init.php';
   echo "Host: " . getenv('DB_HOST') . "\n";
   echo "User: " . getenv('DB_USER') . "\n";
   echo "Database: " . getenv('DB_NAME') . "\n";
   ?>
   ```

2. Test MySQL connection from command line:

   ```bash
   mysql -h localhost -u username -p databasename -e "SELECT 1;"
   ```

3. Verify database user has correct permissions:

   ```sql
   SHOW GRANTS FOR 'username'@'localhost';
   -- Should include: GRANT ALL PRIVILEGES ON databasename.* TO 'username'@'localhost';
   ```

4. If remote database, verify firewall allows connection:

   ```bash
   telnet database.example.com 3306
   ```

---

### Database Migrations Won't Apply

Schema provisioning moved from raw SQL dumps (`1-schema.sql` through
`4-sample-data.sql`) to Phinx migrations + seeds in v2.29.1 — see
[Database-Migrations-and-Deployment](Database-Migrations-and-Deployment.md).
A fresh environment is built with `scripts/provision-schema.sh`; an existing
one applies pending migrations with `composer migrate`.

**Symptom**: `AddElanregistryBaseline: 'cars' already exists on this
environment` when running `composer migrate`.

**Causes**:

- This is a genuine dev/prod environment that predates Phinx — it needs a
  one-time manual `phinxlog` stamp instead of running the baseline migration
  for real (see `docs/development/DEPLOYMENT.md`, "One-Time: Stamping the
  ElanRegistry Baseline Migration").
- A prior run of this exact migration failed part-way through — DDL cannot
  be rolled back, so tables it already created (including `cars`) can
  persist even though the run as a whole did not complete or get recorded
  in `phinxlog`. If you did not already have a converted UserSpice install
  before running `composer migrate`, this is the case: do **not** stamp
  `phinxlog` — drop the schema and re-run `scripts/provision-schema.sh`
  instead.

**Solutions**:

1. Check what's pending vs. applied:

   ```bash
   composer migrate:status
   ```

2. Check what exists:

   ```sql
   SHOW TABLES LIKE 'cars%';
   SELECT * FROM phinxlog;
   ```

3. To start a test/dev environment over from scratch:

   ```bash
   # BACKUP FIRST if there's data you care about!
   mysqldump -u username -p database_name > backup.sql

   # Drop the schema, then re-provision from scratch
   mysql -u username -p -e "DROP DATABASE database_name; CREATE DATABASE database_name;"
   ./scripts/provision-schema.sh
   ```

Migrations and seeds are idempotent — `composer migrate` skips anything
already in `phinxlog`, and `composer seed:run` re-checks row counts before
inserting, so re-running either after a partial failure self-heals rather
than duplicating data.

---

### npm install Warnings

**Symptom**: `npm install` prints a vulnerability warning and/or an
`install-scripts` warning:

```text
1 high severity vulnerability
...
npm warn install-scripts 2 packages have install scripts not yet covered by allowScripts:
npm warn install-scripts   esbuild@0.28.1 (postinstall: node install.js)
```

**Causes**: These are two unrelated, expected things — dependencies change
over time, so seeing one or both on a given install is normal.

**Solutions**:

1. **Vulnerability warning** — run `npm audit` to see details, then
   `npm audit fix` to apply any non-breaking fix. Re-run `npm audit` to
   confirm `found 0 vulnerabilities`. If no fix is available without a
   breaking major-version bump (`npm audit fix --force`), stop and raise it
   rather than forcing the upgrade — check whether the vulnerable path is
   actually reachable (e.g. a dev-only transitive dependency) before
   deciding.

2. **`install-scripts` warning** — npm 11+ blocks lifecycle (`install`/
   `postinstall`) scripts for packages not yet allowlisted, as a
   supply-chain guard. Review what's pending and why with
   `npm install-scripts ls`, then approve packages you recognize and trust
   (e.g. `esbuild` — its postinstall fetches the platform-specific binary
   `npm run build` needs; `fsevents` — an optional macOS-only file watcher):

   ```bash
   npm install-scripts approve <pkg> [<pkg>...]
   ```

   Only approve packages whose install script's purpose you understand.
   This writes an allowlist entry to `package.json`/`package-lock.json` —
   commit the resulting changes.

---

### Turnstile Not Appearing

**Symptom**: The Cloudflare Turnstile widget doesn't show on login,
registration, or forgot-password forms.

**Causes**:

- `TURNSTILE_SITE_KEY` not set in `.env`
- `composer seed:run` hasn't been run, or the Hooker plugin isn't active
- Domain not on the Cloudflare Turnstile allowlist
- cURL not enabled in PHP

**Solutions**:

1. Verify `TURNSTILE_SITE_KEY` is set in `.env`
2. Verify the seeds have run (see [Registry Installation:
   Production](Registry-Installation-Production#step-51-reference-and-configuration-seeds))
   and the Hooker plugin is active
3. Check that the Cloudflare Turnstile domain allowlist includes your domain
4. Verify cURL is enabled in PHP:

   ```bash
   php -m | grep curl
   ```

---

### Menu Navigation Issues

**Symptom**: Navigation menus are missing or incomplete.

**Causes**: The ElanRegistry template uses the Classic Menu system (`menus`
table), which can be empty or partially populated.

**Solutions**:

1. Verify the menu table is populated:

   ```sql
   SELECT COUNT(*) FROM menus; -- Should be ~33 items
   ```

2. Menu permissions are configured via the `groups_menus` table — verify
   the logged-in user's group has the expected menu items assigned

---

## Page Access Issues

## Code-level problems

Symptoms that appear once the application is running — permission errors, CSRF
failures, empty query results, type errors, missing messages — are documented
beside the code that causes them:

| Symptom | Where |
| --- | --- |
| "Page not registered", permission denied, constant redirect to login | [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control), then run `21-Fix-Page-Permissions.php` |
| Server variables behaving oddly behind Cloudflare | [PAGE_LOADING_FLOW.md][plf] — Server Environment Globals |
| CSRF token validation failing | [CODING_STANDARDS.md][cs] — Security Standards |
| Type errors from database values | [STRICT_TYPE_HANDLING.md][sth] |
| Query returns nothing when rows exist | [DATABASE.md][db] — check `cars.user_id`, not a junction table |
| API errors, messages not displaying | [ERROR_HANDLING.md][eh] |
| Image upload failures | [CLASSES.md][classes] — `CarImageProcessor` |

That split is deliberate. This page covers what breaks **before** you have the
application running; anything that requires reading the code to diagnose belongs
with the code, where a fix updates both together.

[plf]: https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md
[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[sth]: https://github.com/elan-registry/registry/blob/main/docs/development/STRICT_TYPE_HANDLING.md
[db]: https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md
[eh]: https://github.com/elan-registry/registry/blob/main/docs/development/ERROR_HANDLING.md
[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md

## Getting more help

- [Registry Installation](Registry-Installation) — setup from zero
- [SYSTEM_OVERVIEW.md][overview] — what the system does, and what is known broken
- [UserSpice Knowledge Base](https://userspice.com/kb/) — framework questions

[overview]: https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — scoped to setup/environment; code-level symptoms moved to the repo

**Previous**: [Database Migrations and Deployment](Database-Migrations-and-Deployment) | **Home**: [Home](Home) | **Next**: [Architecture Decision Records](Architecture-Decision-Records)
