# Registry Installation: Production

Continues from [Registry Installation](Registry-Installation) after UserSpice
and the registry code are in place. Covers `.env` for production, installing
runtime-only dependencies, database setup, and Brevo. See
[Database Migrations and Deployment](Database-Migrations-and-Deployment) for
deploying the result.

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
- **Admin & Feedback Email Recipients** (recommended): `ADMIN_EMAILS`
  (comma-separated if multiple) and `FEEDBACK_EMAIL` — both fall back to
  `registrar@elanregistry.org` if omitted. Set these explicitly for a
  production install rather than relying on the fallback.

**Image and other app config:** limits like max photos per car, upload size,
and transfer-request expiry are **not** `.env` values — they're checked-in
PHP constants in `usersc/includes/config.php` (e.g. `ELAN_IMAGE_MAX`,
`ELAN_IMAGE_UPLOAD_MAX_SIZE`, `TRANSFER_REQUEST_EXPIRY_DAYS`). Review that
file directly if this install needs different limits than the repo defaults.
There is no admin UI for these limits.

### Step 3.3: Security Notes

- `.env` must never be committed to version control (it is in `.gitignore`)
- `.htaccess` blocks web access to `.env` files at the server level
- `chmod 600` ensures only the file owner (web server process) can read it
- PHP error logging comes from a `.user.ini` file in the docroot, not from
  `.htaccess`. Create it before the first deploy, so PHP writes errors to a
  log outside the docroot. See
  [PHP Error Logging](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md#php-error-logging).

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

Run `composer show --no-dev` to list the full runtime dependency tree,
including transitive packages.

## Step 5.0: Database Setup

The database is provisioned in three layers:

1. **Stock UserSpice base** — created by the UserSpice installation wizard
   (Step 1.0 of [Registry Installation](Registry-Installation)).
2. **Migrations** — `composer migrate` applies the ElanRegistry baseline
   migration (custom tables, profile/settings columns, audit triggers,
   foreign keys) plus every later schema delta, and the one-time
   configuration those deltas carry: application settings, the `noowner`
   system account, and the baseline permission tiers
3. **Seeds** — `composer seed:run` populates reference data (car models,
   factory records, and page registrations). Every seed is idempotent.
   Re-running it is a safe no-op.

Phinx tracks which migrations have run (in the `phinxlog` table) and never
re-runs them, so the whole flow is safe to repeat.

**Never hand-edit a migration file after it has been applied to any
environment.** Migrations in `database/migrations/` are named with a
timestamp prefix (e.g., `20260709000000_add_elanregistry_baseline.php`). If
you need to change the schema later, write a new migration.

Prerequisites: `.env` configured (Step 3.0), dependencies installed
(Step 4.0).

```bash
# ElanRegistry schema (baseline migration + all deltas)
composer migrate

# Reference data (all seeds, idempotent)
composer seed:run
```

### Step 5.1: Reference and Configuration Seeds

`composer seed:run` executes all seed classes in `database/seeds/`:

| Seed | Populates |
| --- | --- |
| `CarModelsSeed` | 23 Elan model definitions (from CSV) |
| `ElanFactoryInfoSeed` | 9,762 Lotus factory build records (from CSV) |
| `PageRegistrationSeed` | `pages` rows and their `permission_page_matches` entries, so page-level access control resolves |

Run a single seed with `vendor/bin/phinx seed:run -s <ClassName>`. All seeds
are idempotent and safe to re-run.

**Configuration is applied by migrations, not seeds.** Three things that used
to be seeded now run in Step 5.0's `composer migrate`:

| Migration | Applies |
| --- | --- |
| `UpdateSettingsBaselineDefaults` | ElanRegistry `settings` defaults — the single row UserSpice reads on every page load, including `elan_image_max` |
| `RegisterNoownerAccount` | The `noowner` system account (GDPR reassignment target) |
| `RegisterBaselinePermissions` | Permission tiers 1/2/3 (User, Administrator, Editor) |

They were converted from seeds because a seed is repeatable by design, and
"apply once during provisioning" is migration semantics. To check what a
setting should be, read the migration — it is the source of truth for a
provisioned install.

### Step 5.2: Configure Brevo (Required)

Required for production and for Email Status (> ElanRegistry v2.30.0).

1. Install the Brevo (sendinblue) plugin at version 1.8.0 or later. Car
   verification refuses to turn on below that version.
2. Go to **Admin → Plugins → Configure Brevo**
3. Enter your Brevo API key, sender name, sender email, and reply-to address
4. Save, then **Activate Override** to route all `email()` calls through Brevo.
   If the plugin page offers to replace `override.php` with the bundled
   version, accept it. Otherwise the Verification tab reports Brevo not ready.
5. Set **Tag untagged mail** to **Calling file name**
6. Use **Test Email** to confirm end-to-end delivery

See [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md) for full Brevo account setup (domain
verification, DNS records).

### Step 5.3: Configure the Cron Transport (Required)

UserSpice's Cron Manager only lists jobs. A scheduled request must call
`users/cron/cron.php` to run them. The Registry's scheduled jobs (verification
sends and reconciliation, ElanRegistry v2.30.3+) depend on this.

1. In cPanel → **Cron Jobs**, add an entry that requests the endpoint every
   10 minutes:

   ```text
   */10 * * * * /usr/bin/curl -fsS -o /dev/null https://<your-host>/users/cron/cron.php
   ```

2. Let it fire once, then read the source IP from the `CronRequest` entry in
   **Admin → Logs**. Behind Cloudflare this is the server's public IP, not
   `127.0.0.1`.
3. Set **Admin → Settings → General → `cron_ip`** to that exact IP. Never leave
   it blank — blank allows anyone to trigger every job.
4. Confirm a rejected request from another IP appears as `Cron request DENIED`
   in Admin → Logs, and that Cron Manager shows a fresh last-run time.

Interval semantics, the allowlist table, and the contract every cron job must
honour are owned by
[DEPLOYMENT.md — Cron Transport](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md#cron-transport-userspice-cron-manager).

The git `post-receive` hook automates deployment, dependency installation, and
migrations. See
[Database Migrations and Deployment](Database-Migrations-and-Deployment)
for the hook mechanics, deployment sequence, and failure recovery.
(File permissions, database security, and API key handling are covered in
[Registry Installation's Step 0.0](Registry-Installation#step-00-security-considerations),
before you got this far.)

Now continue to [Registry Installation](Registry-Installation#step-60-log-in-and-install-plugins)
to log in, install plugins, verify settings, and test the install.

## Related Documentation

- [Registry Installation](Registry-Installation) — shared setup and plugin
  configuration
- [Registry Installation: Development](Registry-Installation-Development) —
  local development setup
- [Database Migrations and Deployment](Database-Migrations-and-Deployment) —
  Phinx migrations and the post-receive hook in depth
- [Troubleshooting Guide](Troubleshooting-Guide) — common problems

---

**Last Updated**: 2026-10-12
**Applies to Versions**: v2.30.3+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Registry Installation](Registry-Installation) | **Home**: [Home](Home) | **Next**: [Database Migrations and Deployment](Database-Migrations-and-Deployment)
