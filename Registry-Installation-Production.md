# Registry Installation: Production

Continues from [Registry Installation](Registry-Installation) after UserSpice
and the registry code are in place. Covers `.env` for production, installing
runtime-only dependencies, database setup, Brevo, and deployment.

> **Note:** This installation guide is currently being rewritten for
> Elan Registry v2.29.1 and may not yet reflect every recent change.

## Step 3.0: Configure Environment Variables

The application uses `vlucas/phpdotenv` to load a plaintext `.env` file at
boot. The `.env` file must exist and be readable before the site boots.

### Step 3.1: Create `.env`

Copy the template from the repository and fill in your credentials. The
`.env` file lives in the site root (the same directory as `z_us_root.php`):

```bash
cp .env.example .env
# Edit .env with your credentials, then restrict permissions —
# readable by web server only
chmod 600 .env
chown www-data:www-data .env
```

### Step 3.2: Environment Variables

- **Database Configuration** (required):
  - `DB_HOST` — Database server hostname or IP
  - `DB_USER` — Database username
  - `DB_PASS` — Database password
  - `DB_NAME` — Database name
  - `DB_PORT` — optional, defaults to `3306`
- **Turnstile Bot Protection** (required in production — obtain from
  Cloudflare Dashboard → Turnstile):
  - `TURNSTILE_SITE_KEY` — Cloudflare Turnstile site key
  - `TURNSTILE_SECRET_KEY` — Cloudflare Turnstile secret key

### Step 3.3: Security Notes

- `.env` must never be committed to version control (it is in `.gitignore`)
- `.htaccess` blocks web access to `.env` files at the server level
- `chmod 600` ensures only the file owner (web server process) can read it

## Step 4.0: Install Dependencies

All PHP dependencies are managed by a single root `composer.json` — there is
no separate `usersc/` composer install.

```bash
composer install --no-dev --optimize-autoloader
```

This installs the runtime dependencies (`vlucas/phpdotenv` and Phinx), which
must be present before the site boots. Node/npm dependencies are
development-only (build tooling, ESLint, Playwright) and are not required on
a production server.

**Runtime Dependencies (`vendor/`):**

- `vlucas/phpdotenv` (^5.6) — Loads the plaintext `.env` file at boot
- `robmorgan/phinx` (^0.16) — Database migration and seed runner
  (`composer migrate`, `composer seed:run`)

## Step 5.0: Database Setup

The database is provisioned in three layers:

1. **Stock UserSpice base** — created by the UserSpice installation wizard
   (Step 1.0 of [Registry Installation](Registry-Installation));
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

Prerequisites: `.env` configured (Step 3.0), dependencies installed
(Step 4.0).

```bash
# ElanRegistry schema (baseline migration + all deltas)
composer migrate

# Reference and configuration data (all seeds, idempotent)
composer seed:run
```

### Step 5.1: Reference and Configuration Seeds

`composer seed:run` executes all seed classes in `database/seeds/`:

| Seed | Populates |
| --- | --- |
| `CarModelsSeed` | 23 Elan model definitions (from CSV) |
| `ElanFactoryInfoSeed` | 9,762 Lotus factory build records (from CSV) |
| `NoownerSeed` | The `noowner` system account (GDPR reassignment target) |
| `SettingsBaselineSeed` | Default ElanRegistry application settings (the single `settings` row UserSpice reads on every page load) |

Run a single seed with `vendor/bin/phinx seed:run -s <ClassName>`. All seeds
are idempotent and safe to re-run.

### Step 5.2: Configure Brevo (Required)

Required for production and for Email Status (> ElanRegistry v2.30.0).

1. Go to **Admin → Plugins → Configure Brevo**
2. Enter your Brevo API key, sender name, sender email, and reply-to address
3. Save, then **Activate Override** to route all `email()` calls through Brevo
4. Use **Test Email** to confirm end-to-end delivery

See [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md) for full Brevo account setup (domain
verification, DNS records).

Now continue to [Registry Installation](Registry-Installation#step-60-log-in-and-install-plugins)
to log in, install plugins, and configure general settings.

## Step 6.0: Deployment

Deployment — including dependency install and migrations — is automated by
a git `post-receive` hook on push. See [Database Migrations and
Deployment](Database-Migrations-and-Deployment) for the hook mechanics,
deployment sequence, and failure recovery. This section covers only what
that page doesn't.

### Step 6.1: Before the First Push

**Stage `.env` on the server** — create or update `.env` with all required
variables (Step 3.0 above) so database access works immediately after the
push:

```bash
chmod 600 .env
```

### Step 6.2: Push Tags First, Then Code

```bash
git push prod --tags
git push prod main
```

The post-receive hook writes the `VERSION` file with `git describe` during
the branch push, so the release tag must already be on the server — pushing
tags after `main` leaves the previous version displayed in the footer.

### Step 6.3: Manual Follow-Ups

Only when applicable, after the hook completes:

- If the release added new pages or admin scripts, run
  `app/admin/scripts/maintenance/21-Fix-Page-Permissions.php` (on test
  first, then prod) to register them in UserSpice's permission table
- Verify the footer version display matches the release tag

### Step 6.4: Security Considerations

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

### Step 6.5: Deployment Verification Checklist

After deployment, verify the following:

- [ ] Turnstile challenge appears on login, registration, and forgot password forms
- [ ] Pages have appropriate UserSpice permission levels
- [ ] Contact forms send to correct email addresses
- [ ] Version information displays correctly in footer
- [ ] Test critical workflows: car registration, editing, contact forms
- [ ] CSP policy allows all required external resources
- [ ] All automated tests pass

## Step 7.0: Production Smoke Tests

```bash
# Smoke test public pages against a live deployment
npm run test:e2e:test         # test.elanregistry.org
npm run test:e2e              # elanregistry.org
```

See [TESTING_STRATEGY.md](https://github.com/elan-registry/registry/blob/main/docs/development/TESTING_STRATEGY.md) for the full tier breakdown.

## Step 8.0: Upgrading an Existing Installation

> ⚠️ **Warning**: This procedure has not been run or verified by the wiki
> maintainer. Treat it as a starting point, not a guaranteed-working
> procedure — test it against a non-production copy first and confirm each
> step against [Database Migrations and Deployment](Database-Migrations-and-Deployment)
> before relying on it in production.

### Step 8.1: Development / Manual

```bash
git pull
composer install
composer migrate
```

`composer seed:run` is safe to re-run at any time (all seeds are idempotent)
but is only necessary when a release adds new reference data.

### Step 8.2: Production

Deployment — including dependency install and migrations — is automated by
the git `post-receive` hook on push. See **Step 6.0: Deployment** above.

> **Pre-Phinx databases:** dev and prod databases that existed before Phinx
> was introduced needed a one-time manual step to "stamp" the ElanRegistry
> baseline migration as already-applied (so Phinx doesn't try to re-create
> tables that already exist) — see [DEPLOYMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md#one-time-stamping-the-elanregistry-baseline-migration).
> This does **not** apply to a fresh install following this guide: a
> database provisioned via Step 5.0 above never needs stamping, because the
> baseline migration is the first thing Phinx ever runs against it.

## Related Documentation

- [Registry Installation](Registry-Installation) — shared setup and plugin
  configuration
- [Registry Installation: Development](Registry-Installation-Development) —
  local development setup
- [Database Migrations and Deployment](Database-Migrations-and-Deployment) —
  Phinx migrations and the post-receive hook in depth
- [Troubleshooting Guide](Troubleshooting-Guide) — common problems

---

**Last Updated**: 2026-08-16
**Applies to Versions**: v2.29.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Registry Installation](Registry-Installation) | **Home**: [Home](Home) | **Next**: [Database Migrations and Deployment](Database-Migrations-and-Deployment)
