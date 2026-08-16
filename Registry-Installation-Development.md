# Registry Installation: Development

Continues from [Registry Installation](Registry-Installation) after UserSpice
and the registry code are in place. Covers `.env` for local development,
installing dependencies, database setup, sample data, and local test suites.

> **Note:** This installation guide is currently being rewritten for
> Elan Registry v2.29.1 and may not yet reflect every recent change.

## Step 3: Configure Environment Variables

The application uses `vlucas/phpdotenv` to load a plaintext `.env` file at
boot. The `.env` file must exist and be readable before the site boots.

### Create `.env`

Copy the template from the repository and fill in your credentials. The
`.env` file lives in the site root (the same directory as `z_us_root.php`):

```bash
cp .env.example .env
```

### Environment Variables

- **Database Configuration** (required):
  - `DB_HOST` — Database server hostname or IP
  - `DB_USER` — Database username
  - `DB_PASS` — Database password
  - `DB_NAME` — Database name
  - `DB_PORT` — optional, defaults to `3306`
- **Turnstile Bot Protection** (optional): omit both `TURNSTILE_SITE_KEY`
  and `TURNSTILE_SECRET_KEY` to disable the CAPTCHA — recommended for local
  development, since Turnstile's HTTPS requirement fails on plain
  `http://localhost`

**Development email:** use [Mailtrap.io](https://mailtrap.io) (free tier)
to capture outgoing mail without sending it — no Brevo account needed
locally. See [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md) for `.env.test.local` and the
`cloudflared` tunnel needed to test the live Turnstile widget over HTTPS on
localhost.

## Step 4: Install Dependencies

All PHP dependencies are managed by a single root `composer.json` — there is
no separate `usersc/` composer install.

```bash
# Runtime + dev tools (PHPUnit, PHPStan)
composer install

# Node dependencies (build tooling, ESLint, Playwright tests)
npm install

# Pre-commit quality checks (recommended)
./scripts/setup-git-hooks.sh
```

If `npm install` warns about vulnerabilities or blocked install scripts,
see [Troubleshooting Guide: npm install Warnings](Troubleshooting-Guide#npm-install-warnings).

**Runtime Dependencies (`vendor/`):**

- `vlucas/phpdotenv` (^5.6) — Loads the plaintext `.env` file at boot
- `robmorgan/phinx` (^0.16) — Database migration and seed runner
  (`composer migrate`, `composer seed:run`)

**Development-Only Dependencies (`vendor/`):**

- `phpunit/phpunit` (^12.0) — Unit/integration testing framework
- `phpstan/phpstan` (^2.1) — Static analysis for code quality
- `phpstan/phpstan-phpunit` (^2.0) — PHPUnit extensions and rules for PHPStan

Optional developer-only UserSpice plugins (`db_explainer`, `ai_prompts`) are
covered in [Developer Tools](Developer-Tools) — install them the same way as
the required plugins once you reach that step.

## Step 5: Database Setup

The database is provisioned in three layers:

1. **Stock UserSpice base** — created by the UserSpice installation wizard
   (Step 1 of [Registry Installation](Registry-Installation));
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

### Sample Data (Optional)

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

If you're leaving Turnstile disabled (recommended for local development —
see Step 3), skip this. Otherwise, register the five Cloudflare Turnstile
hooks via the seed script:

```bash
mysql -u username -p database_name < database/seed-turnstile-hooks.sql
```

This registers the hooks that activate Turnstile on login, registration, and
password-reset forms. The script uses `INSERT IGNORE` and is safe to re-run.

Now continue to [Registry Installation](Registry-Installation#log-in-and-install-plugins)
to log in, install plugins, and configure general settings.

## Configure Mailtrap.io

1. Go to **Dashboard → Email Server Settings**
2. Refer to the [Mailtrap.io installation guide](https://mailtrap.io) for
   SMTP credentials

## Local Verification

```bash
# Unit tests — mocked, no database, <30s
composer test:quick

# Full local Playwright suite (requires a local server at http://localhost:9999)
npm run playwright:test

# Targeted local suites
npm run playwright:security   # Security tests
npm run playwright:maps       # Maps & charts (self-hosted MapLibre GL, no API keys)
npm run playwright:csp        # Content Security Policy validation
```

`npm test` (no arguments) prints a summary of all available test commands,
including which need `TEST_USERNAME`/`TEST_PASSWORD` in `.env.local`. See
[TESTING_STRATEGY.md](https://github.com/elan-registry/registry/blob/main/docs/development/TESTING_STRATEGY.md) for the full tier breakdown.

**Manual checks:**

- [ ] Log in and out with the admin account from Step 1 (the master account)
- [ ] Turnstile challenge appears on login, registration, and forgot-password
      forms (if enabled)
- [ ] Contact forms send mail (check Mailtrap)
- [ ] Car registration, editing, and image upload work end-to-end
- [ ] Navigation menus render (see [Troubleshooting Guide: Menu Navigation
      Issues](Troubleshooting-Guide#menu-navigation-issues) if not)

## Related Documentation

- [Registry Installation](Registry-Installation) — shared setup and plugin
  configuration
- [Registry Installation: Production](Registry-Installation-Production) —
  production `.env`, Brevo, deployment
- [Troubleshooting Guide](Troubleshooting-Guide) — common problems
- [Developer Tools](Developer-Tools) — static analysis and code quality tools

---

**Last Updated**: 2026-08-16
**Applies to Versions**: v2.29.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Registry Installation](Registry-Installation) | **Home**: [Home](Home) | **Next**: [Developer Tools](Developer-Tools)
