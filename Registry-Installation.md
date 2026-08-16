# Registry Installation

This document provides step-by-step instructions for setting up the
Lotus Elan Registry application on your server.

## Prerequisites

- **PHP 8.2.29+** (tested with PHP 8.2.29 CLI)
- **MySQL 8.0+**
- **Composer** for PHP dependency management
- **Node.js 20** (matches CI) — needed only for build tooling, linting, and
  the JavaScript/Playwright test suites, not to run the site itself
- **Web server** (Apache/Nginx) with `mod_rewrite` enabled
- **Git**
- A `mysql` CLI client on `$PATH` (used for the SQL imports during database
  setup: Turnstile hooks, optional sample data, from-scratch provisioning)

### API Keys and External Services

| Service | Required? | Purpose |
| --- | --- | --- |
| **Brevo (Sendinblue)** | Required in production | Transactional email delivery (password resets, contact forms, notifications) — 300 emails/day free tier |
| **Cloudflare Turnstile** | Optional | Bot protection on login, registration, and password-reset forms. Omit both `TURNSTILE_*` keys to disable it (useful for local development) |

**Development email:** use [Mailtrap.io](https://mailtrap.io) (free tier) to
capture outgoing mail without sending it — no Brevo account needed locally.
See [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md) for local database and Turnstile-testing
specifics (local server setup, `.env.test.local`, `cloudflared` tunnel for
testing the live Turnstile widget over HTTPS on localhost).

## Step 1: Install UserSpice Framework

The Elan Registry is built on top of UserSpice for user authentication and
management. Install UserSpice and get it running first:

1. **Download UserSpice**: Visit [https://userspice.com](https://userspice.com)
   and download UserSpice 6.1.4 or later
    - or visit https://github.com/mudmin/releases/ and download the UserSpice61.zip as this install guide is based on 6.1.4.  Other versions may have different install instructions.
2. **Extract and Setup**: Extract UserSpice to your web server directory
3. **Database Configuration**: Follow the UserSpice installation wizard to
   configure the database connection
4. **Initial Setup**: Complete the UserSpice installation process and create
   an admin account
5. **Verify Installation**: Ensure you can log in to UserSpice before
   proceeding

> The admin account created during installation receives user `id = 1` —
> the **master account**. The registry hardcodes `$master_account = [1]`
> (`users/init.php`), granting that account unconditional admin access to
> every permission-gated page.

## Step 2: Install the Registry on Top of UserSpice

The registry code installs on top of the running UserSpice installation.
After copying the registry files, you will not be able to log in until
Step 4 (Install Dependencies) is complete.

```bash
# Navigate to your web server directory (where UserSpice is installed)
cd /path/to/your/webserver

# The directory already contains UserSpice, so clone to a temporary
# directory and merge (the /. form copies hidden files too — .htaccess,
# .env.example, .githooks, and the .git directory itself)
git clone https://github.com/elan-registry/registry.git temp_registry
cp -R temp_registry/. .
rm -rf temp_registry

# for a specific branch
git clone --branch milestone/v2.29.1 --single-branch https://github.com/elan-registry/registry.git temp_registry
```

**Important notes:**

- The registry ships its own copies of some UserSpice files (e.g.,
  `users/init.php` with `.env` loading) — overwriting them during the merge
  is expected and required
- `usersc/` holds the UserSpice customizations (custom classes, templates,
  overrides) and follows UserSpice's recommended override patterns

## Step 3: Configure Environment Variables

The application uses `vlucas/phpdotenv` to load a plaintext `.env` file at
boot. The `.env` file must exist and be readable before the site boots.

### Create `.env`

Copy the template from the repository and fill in your credentials. The
`.env` file lives in the site root (the same directory as `z_us_root.php`):

```bash
cp .env.example .env
# Edit .env with your credentials, then restrict permissions —
# readable by web server only
chmod 600 .env
chown www-data:www-data .env
```

### Environment Variables

- **Database Configuration** (required):
  - `DB_HOST` — Database server hostname or IP
  - `DB_USER` — Database username
  - `DB_PASS` — Database password
  - `DB_NAME` — Database name
  - `DB_PORT` — optional, defaults to `3306`
- **Turnstile Bot Protection** (optional — obtain from Cloudflare Dashboard → Turnstile):
  - `TURNSTILE_SITE_KEY` — Cloudflare Turnstile site key
  - `TURNSTILE_SECRET_KEY` — Cloudflare Turnstile secret key
  - Omit both keys to disable the CAPTCHA (useful for local development,
    where Turnstile's HTTPS requirement fails on plain `http://localhost`)

### Security Notes

- `.env` must never be committed to version control (it is in `.gitignore`)
- `.htaccess` blocks web access to `.env` files at the server level
- `chmod 600` ensures only the file owner (web server process) can read it

## Step 4: Install Dependencies

All PHP dependencies are managed by a single root `composer.json` — there is
no separate `usersc/` composer install.

### Production Installation

```bash
composer install --no-dev --optimize-autoloader
```

This installs the runtime dependencies (`vlucas/phpdotenv` and Phinx), which
must be present before the site boots.

### Development Installation

```bash
# Runtime + dev tools (PHPUnit, PHPStan)
composer install

# Node dependencies (build tooling, ESLint, Playwright tests)
npm install

# Pre-commit quality checks (recommended)
./scripts/setup-git-hooks.sh
```

**If `npm install` warns about vulnerabilities or blocked install scripts:**

```text
1 high severity vulnerability
...
npm warn install-scripts 2 packages have install scripts not yet covered by allowScripts:
npm warn install-scripts   esbuild@0.28.1 (postinstall: node install.js)
```

These are two unrelated, expected things — dependencies change over time, so
seeing one or both on a given install is normal:

- **Vulnerability warning** — run `npm audit` to see details, then
  `npm audit fix` to apply any non-breaking fix. Re-run `npm audit` to
  confirm `found 0 vulnerabilities`. If no fix is available without a
  breaking major-version bump (`npm audit fix --force`), stop and raise it
  rather than forcing the upgrade — check whether the vulnerable path is
  actually reachable (e.g. a dev-only transitive dependency) before deciding.
- **`install-scripts` warning** — npm 11+ blocks lifecycle (`install`/
  `postinstall`) scripts for packages not yet allowlisted, as a supply-chain
  guard. Review what's pending and why with `npm install-scripts ls`, then
  approve packages you recognize and trust (e.g. `esbuild` — its postinstall
  fetches the platform-specific binary `npm run build` needs; `fsevents` — an
  optional macOS-only file watcher):

  ```bash
  npm install-scripts approve <pkg> [<pkg>...]
  ```

  Only approve packages whose install script's purpose you understand. This
  writes an allowlist entry to `package.json`/`package-lock.json` — commit
  the resulting changes.

**Runtime Dependencies ( vendor/`):**

- `vlucas/phpdotenv` (^5.6) — Loads the plaintext `.env` file at boot
- `robmorgan/phinx` (^0.16) — Database migration and seed runner
  (`composer migrate`, `composer seed:run`)

**Development-Only Dependencies (`vendor/`):**

- `phpunit/phpunit` (^12.0) — Unit/integration testing framework
- `phpstan/phpstan` (^2.1) — Static analysis for code quality
- `phpstan/phpstan-phpunit` (^2.0) — PHPUnit extensions and rules for PHPStan

## Step 5: Database Setup

The database is provisioned in three layers:

1. **Stock UserSpice base** — created by the UserSpice installation wizard
   (Step 1);
2. **Migrations** — `composer migrate` applies the ElanRegistry baseline
   migration (custom tables, profile/settings columns, audit triggers,
   foreign keys) plus every later schema delta
3. **Seeds** — `composer seed:run` populates reference and configuration
   data; every seed is idempotent (re-running is a safe no-op)

Phinx tracks which migrations have run (in the `phinxlog` table) and never
re-runs them, so the whole flow is safe to repeat.

**Never hand-edit a migration file after it has been applied to any
environment.** Migrations in `database/migrations/` are named with a
timestamp prefix (e.g., `20260709000000_add_elanregistry_baseline.php`); if
a change is needed after the fact, write a new migration instead.

Prerequisites: `.env` configured (Step 3), dependencies installed (Step 4).

### Standard Install (UserSpice installed in Step 1)

The UserSpice installation wizard already created the stock UserSpice
tables — layer 1 is done. Add the ElanRegistry schema and data:

```bash
# ElanRegistry schema (baseline migration + all deltas)
composer migrate

# Reference and configuration data (all seeds, idempotent)
composer seed:run
```

### Reference and Configuration Seeds

`composer seed:run` executes all seed classes in `database/seeds/`:

| Seed | Populates |
| --- | --- |
| `CarModelsSeed` | 23 Elan model definitions (from CSV) |
| `ElanFactoryInfoSeed` | 9,762 Lotus factory build records (from CSV) |
| `NoownerSeed` | The `noowner` system account (GDPR reassignment target) |
| `SettingsBaselineSeed` | Default ElanRegistry application settings (the single `settings` row UserSpice reads on every page load) |

Run a single seed with `vendor/bin/phinx seed:run -s <ClassName>`. All seeds
are idempotent and safe to re-run.

### Sample Data (Optional — Development/Testing Only)

**⚠️ Development/testing only** — do not run this in production.

**✅ Safe to run multiple times.** Adds a sample user and car for testing and
demonstration:

```bash
mysql -u username -p database_name < database/4-sample-data.sql
```

Creates:

- **Sample user**: `sample_user` (`sample@elanregistry.org`, password
  `password123` — change after first login), email verified, standard
  (non-admin) permissions
- **Sample car**: 1973 Lotus Elan S4 SE FHC (Chassis: 45/0123A) with a full
  restoration story, 3 images, and ownership/audit history

Useful for exercising car registration/editing, image handling, ownership
transfers, location features, contact forms, and permission restrictions
without touching real data.

### Register Turnstile Hooks

Register the five Cloudflare Turnstile hooks via the seed script:

```bash
mysql -u username -p database_name < database/seed-turnstile-hooks.sql
```

This registers the hooks that activate Turnstile on login, registration, and
password-reset forms. The script uses `INSERT IGNORE` and is safe to re-run.
(Skip this if you're leaving Turnstile disabled by omitting the
`TURNSTILE_*` keys — see Step 3.)

Alternatively, add the five hooks manually via Admin → Plugins → Hooker →
Configure once the Hooker plugin is active (Step 6):

| Page | Position | Hook file |
| --- | --- | --- |
| `login.php` | `form` | `hooks/login_form_turnstile.php` |
| `login.php` | `post` | `hooks/post_turnstile.php` |
| `join.php` | `form` | `hooks/join_form_turnstile.php` |
| `joinAttempt` | `body` | `hooks/post_turnstile.php` |
| `forgot_password.php` | `post` | `hooks/post_turnstile.php` |

## Step 6: Log In and Install Plugins

### 6.1 Log In as the Master Account

Log in with the admin account created during the UserSpice installation
(Step 1). That account has `id = 1`, which `users/init.php` hardcodes as the
**master account** — every permission check (`hasPerm()`, `securePage()`,
plugin activation, the admin panel) grants it unconditional access
regardless of what rows exist in the `permissions` /
`user_permission_matches` tables.

### 6.2 Install and Activate Required Plugins

The plugins are **not in the repository** (`usersc/plugins/` is gitignored,
apart from the project's own hook files). Each must be downloaded, installed,
and activated through UserSpice's Plugin Manager:

1. **Get a UserSpice API key**: obtain a (free) API key from
   [userspice.com](https://userspice.com) and install it via the
   **General Settings** tab — the Plugin Manager requires it to download
   plugins.
2. Log in as the master/admin account and go to **Admin → Plugin Manager**.
3. **Download**, **Install**, then **Activate**, each of the four required
   plugins:

| Plugin | Purpose |
| --- | --- |
| **Auto Assign Usernames** | Hides the username field and auto-assigns usernames on registration |
| **getSettings Function** | Provides global settings access via `getSettings()` |
| **Hooker Plugin** | Custom hooks system for code injection points (required for Turnstile hooks above; may only require an update) |
| **Brevo Sendinblue Plugin** | API-based email delivery, replacing PHP mail() (300 emails/day free) |

When finished, all four plugins should show **Active** in the Plugin Manager.

> The repository does ship the project's Turnstile hook **files**
> (`usersc/plugins/hooker/hooks/`) — the clone puts them in place, but they
> only take effect once the Hooker plugin itself is installed and the hooks
> are registered (Step 5).

> **Note on spam protection:** Cloudflare Turnstile (v2.18.0+) is built into
> the registry code directly — it is not a UserSpice plugin and needs no
> separate installation, only the hooks registered in Step 5 and the
> `TURNSTILE_*` keys in `.env`.

Optional developer plugins (not required for a working install):
`db_explainer` (DB-introspection tool) and `ai_prompts` (Claude Code context
prompts — the project's custom prompts under
`usersc/plugins/ai_prompts/custom_prompts/` are tracked in the repository).

### 6.3 Required Manual Settings

- **General Settings**
  - Site Name
  - Copyright Message
  - Disable Database-Driven Navigation
  - Enable User Permission Restrictions
  - Enable Password Logins
  - Passwordless Code Length 6 or higher
  - Redirect After Login set to users/account.php

- **Registration & Password Settings** (recommended settings)
  - Allow New User Registration - Yes
  - Registration Vericode Expiry (in hours) - 24 hours
  - Allow users to change their Usernames and Emails set to "Cannot change username but can change email"
  - Password Reset Vericode Expiry (in minutes) - 90 mins
  - Enforce Password Rules? - Yes

Other settings are up to you but may not have been tested.

### 6.4 Configure Brevo (Required for Production and Email Status (> ElanRegistry v2.30.0))

1. Go to **Admin → Plugins → Configure Brevo**
2. Enter your Brevo API key, sender name, sender email, and reply-to address
3. Save, then **Activate Override** to route all `email()` calls through Brevo
4. Use **Test Email** to confirm end-to-end delivery

See [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md) for full Brevo account setup (domain
verification, DNS records) and the local Mailtrap alternative for
development.

### 6.5 Configure Mailtrap.io (Recommended for Development)

1. Go to **Dashboard → Email Server Settings**
2. Refer to the mailtrap.io installation guide - https://mailtrap.io

### 6.6 Register Page Permissions

`SettingsBaselineSeed` only populates the `settings` table — it does not
touch the `pages` or `permission_page_matches` tables, so the `pages` table
is empty on a fresh install. UserSpice can lazily register a page's
permissions the first time each individual page is visited, but that means
hitting a "please confirm permission settings" prompt one page at a time.

Instead, as the master/admin account, run the bulk fix script once, right
after activating plugins:

1. Navigate to `/app/admin/scripts/maintenance/21-Fix-Page-Permissions.php`
   in your browser (or via the Admin Panel's maintenance scripts menu)
2. Follow its two-step confirmation — it backs up the current state
   automatically before making changes

This applies the correct public/admin/editor/owner permission pattern to
every page in the application in one pass. Re-run it after any release that
adds new pages or admin scripts (see [CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)).

## Step 7: Post-Installation Verification

```bash
# Unit tests — mocked, no database, <30s
composer test:quick

# Full local Playwright suite (requires a local server at http://localhost:9999)
npm run playwright:test

# Targeted local suites
npm run playwright:security   # Security tests
npm run playwright:maps       # Maps & charts (self-hosted MapLibre GL, no API keys)
npm run playwright:csp        # Content Security Policy validation

# Smoke test public pages against a live deployment (test or prod)
npm run test:e2e:test         # test.elanregistry.org
npm run test:e2e              # elanregistry.org
```

`npm test` (no arguments) prints a summary of all available test commands,
including which need `TEST_USERNAME`/`TEST_PASSWORD` in `.env.local`. See
[TESTING_STRATEGY.md](https://github.com/elan-registry/registry/blob/main/docs/development/TESTING_STRATEGY.md) for the full tier breakdown.

**Manual checks:**

- [ ] Log in and out with the admin account from Step 1 (the master account)
- [ ] Turnstile challenge appears on login, registration, and forgot-password
      forms (if enabled)
- [ ] Contact forms send mail (check Mailtrap in dev, or the Brevo dashboard
      in production)
- [ ] Car registration, editing, and image upload work end-to-end
- [ ] Navigation menus render (see Troubleshooting → Menu Navigation Issues
      if not)

## Upgrading an Existing Installation

### Development / Manual

```bash
git pull
composer install
composer migrate
```

`composer seed:run` is safe to re-run at any time (all seeds are idempotent)
but is only necessary when a release adds new reference data.

### Production

Deployment — including dependency install and migrations — is automated by
the git `post-receive` hook on push. See **Production Deployment** below.

> **Pre-Phinx databases:** dev and prod databases that existed before Phinx
> was introduced needed a one-time manual step to "stamp" the ElanRegistry
> baseline migration as already-applied (so Phinx doesn't try to re-create
> tables that already exist) — see [DEPLOYMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md#one-time-stamping-the-elanregistry-baseline-migration).
> This does **not** apply to a fresh install following this guide: a
> database provisioned via Step 5 above never needs stamping, because the
> baseline migration is the first thing Phinx ever runs against it.

## Production Deployment

Deployment is automated by a git `post-receive` hook on the server
(`scripts/server-hooks/post-receive`). Pushing to the `prod` remote checks
out the code and runs the install/migration steps — there are no manual
composer or SQL steps in a normal deploy.

### Deployment Steps

1. **Stage `.env` before the first push** — create or update `.env` on the
   server with all required variables (see Step 3 above) so database access
   works immediately after the push:

   ```bash
   chmod 600 .env
   ```

2. **Push tags first, then the code**:

   ```bash
   git push prod --tags
   git push prod main
   ```

   The hook writes the `VERSION` file with `git describe` during the branch
   push, so the release tag must already be on the server — pushing tags
   after `main` leaves the previous version displayed in the footer.

3. **The post-receive hook then runs automatically**:
   - Checks out the pushed code
   - Writes `VERSION` from `git describe --tags`
   - `composer install --no-dev --optimize-autoloader`
   - `composer migrate` — applies any pending migrations
     (**deployment halts if a migration fails**)
   - Vendors Bootstrap source maps (`scripts/vendor-bootstrap-maps.php`)
   - Logs the deployment and removes dev-only files listed in
     `.deployignore` (tests, scripts, docs, etc.)

4. **Manual follow-ups** (only when applicable):
   - If the release added new pages or admin scripts, run
     `app/admin/scripts/maintenance/21-Fix-Page-Permissions.php` (on test
     first, then prod) to register them in UserSpice's permission table
   - Verify the footer version display matches the release tag

### Security Considerations

1. **File Permissions**:

   ```bash
   # Set restrictive permissions on the .env file
   chmod 600 .env
   chown www-data:www-data .env

   # .htaccess blocks web access to .env files at the server level
   # Verify with: curl -I https://yoursite.com/.env (should return 403)
   ```

2. **Database Security**:
   - Use least privilege principle for database user
   - Enable SSL/TLS for database connections
   - Restrict database access to application server only

3. **API Key Security**:
   - Use separate API keys for production
   - Configure Turnstile domain allowlist in Cloudflare Dashboard
   - Monitor API usage and set quotas

### Deployment Verification Checklist

After deployment, verify the following:

- [ ] Turnstile challenge appears on login, registration, and forgot password forms
- [ ] Pages have appropriate UserSpice permission levels
- [ ] Contact forms send to correct email addresses
- [ ] Version information displays correctly in footer
- [ ] Test critical workflows: car registration, editing, contact forms
- [ ] CSP policy allows all required external resources
- [ ] All automated tests pass

## Troubleshooting

### Common Issues

1. **Environment Loading Issues**:
   - Verify `.env` file exists in the site root (same directory as `z_us_root.php`)
   - Check file permissions (`chmod 600`) and ownership (`chown www-data:www-data`)
   - Ensure all required variables (`DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`)
     are present and non-empty
   - Verify `vendor/vlucas/phpdotenv` exists (run `composer install` in the site root)

2. **Database Connection Issues**:
   - Verify credentials in `.env` match the database server configuration
   - Check database server accessibility and user permissions

3. **Turnstile Not Appearing**:
   - Verify `TURNSTILE_SITE_KEY` is set in `.env`
   - Verify Turnstile hooks are registered (Step 5 above) and the Hooker
     plugin is active
   - Check that the Cloudflare Turnstile domain allowlist includes your domain
   - Verify cURL is enabled in PHP (`php -m | grep curl`)

4. **Menu Navigation Issues**:
   - The ElanRegistry template uses the Classic Menu system (`menus` table)
   - If navigation menus are missing, verify the menu table is populated:

     ```sql
     SELECT COUNT(*) FROM menus; -- Should be ~33 items
     ```

   - Menu permissions are configured via `groups_menus` table

5. **Permission Issues / "Please confirm permission settings" prompts**:
   - Run `app/admin/scripts/maintenance/21-Fix-Page-Permissions.php` (Step 6.6)
   - Verify UserSpice page permissions are configured for the affected page

### Debug Environment Loading

`phpdotenv` v5 populates `$_ENV` (not `getenv()`) — see
[ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md#code-usage):

```php
// Check if variables loaded
if (empty($_ENV['DB_HOST'])) {
    error_log('Environment variables not loaded');
}
```

## Support

For installation support or questions:

- Review documentation in this repository
- Check GitHub issues for known problems and solutions
- Visit [elanregistry.org](https://elanregistry.org) for a live example

## References

- [UserSpice Documentation](https://userspice.com)
- [phpdotenv Documentation](https://github.com/vlucas/phpdotenv)
- [Cloudflare Turnstile Documentation](https://developers.cloudflare.com/turnstile/)
- [Environment Configuration Guide](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md)
- [Email System Guide](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
- [Deployment Guide](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)
- [Development Guidelines](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)

---

**Last Updated**: 2026-08-14
**Applies to Versions**: v2.29.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed

**Previous**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) | **Home**: [Home](Home) | **Next**: [Understanding the Page Framework](Understanding-the-Page-Framework)
