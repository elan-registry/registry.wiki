# Registry Installation: Development

Continues from [Registry Installation](Registry-Installation) after UserSpice
and the registry code are in place. Covers `.env` for local development,
installing dependencies, database setup, sample data, and local test suites.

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
```

### Step 3.2: Environment Variables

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
- **Admin & Feedback Email Recipients** (optional): `ADMIN_EMAILS`
  (comma-separated if multiple) and `FEEDBACK_EMAIL` — both fall back to
  `registrar@elanregistry.org` if omitted, so local development usually
  doesn't need these set

**Development email:** use [Mailtrap.io](https://mailtrap.io) (free tier)
to capture outgoing mail without sending it — no Brevo account needed
locally. See [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md) for `.env.test.local` and the
`cloudflared` tunnel needed to test the live Turnstile widget over HTTPS on
localhost.

### Step 3.3: The Other Two Env Files

A development checkout can have two more env files. Each is read by a
different tool, and none of them overrides `.env`:

- **`.env.local`** — read only by Playwright (browser tests). Holds the
  `E2E_*` test-account credentials, `PLAYWRIGHT_BASE_URL` and
  `CAR_ID_STANDARD`. The app never reads it, so don't put database or other
  app settings there — they belong in `.env`.
- **`.env.test.local`** — read only by the PHP integration tests. Points at a
  separate, disposable test database; copy it from
  `.env.test.local.sample`.

Which tool reads which file, and why they stay separate:
[ENVIRONMENT.md — Which File Is Read by What](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md#which-file-is-read-by-what).

**Image and other app config:** limits like max photos per car, upload size,
and transfer-request expiry are **not** `.env` values — they're checked-in
PHP constants in `usersc/includes/config.php` (e.g. `ELAN_IMAGE_MAX`,
`ELAN_IMAGE_UPLOAD_MAX_SIZE`, `TRANSFER_REQUEST_EXPIRY_DAYS`). Review that
file directly if you need to change one; there is no admin UI or `.env` key
for these.

## Step 4.0: Install Dependencies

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

**Development-Only Dependencies (`vendor/`):**

- `phpunit/phpunit` (^12.0) — Unit/integration testing framework
- `phpstan/phpstan` (^2.1) — Static analysis for code quality
- `phpstan/phpstan-phpunit` (^2.0) — PHPUnit extensions and rules for PHPStan

Run `composer show` to list the full dependency tree, including transitive
packages pulled in by the above.

Optional developer-only UserSpice plugins (`db_explainer`, `ai_prompts`) are
covered in [Developer Tools](Developer-Tools) — install them the same way as
the required plugins once you reach that step.

## Step 5.0: Database Setup

The database is provisioned in three layers:

1. **Stock UserSpice base** — created by the UserSpice installation wizard
   (Step 1.0 of [Registry Installation](Registry-Installation));
2. **Migrations** — `composer migrate` applies the ElanRegistry baseline
   migration (custom tables, profile/settings columns, audit triggers,
   foreign keys) plus every later schema delta, and the one-time
   configuration those deltas carry: application settings, the `noowner`
   system account, and the baseline permission tiers
3. **Seeds** — `composer seed:run` populates reference data (car models,
   factory records, page registrations); every seed is idempotent
   (re-running is a safe no-op)

Phinx tracks which migrations have run (in the `phinxlog` table) and never
re-runs them, so the whole flow is safe to repeat.

**Never hand-edit a migration file after it has been applied to any
environment.** Migrations in `database/migrations/` are named with a
timestamp prefix (e.g., `20260709000000_add_elanregistry_baseline.php`); if
a change is needed after the fact, write a new migration instead.

Prerequisites: `.env` configured (Step 3.0), dependencies installed
(Step 4.0).

```bash
# ElanRegistry schema and configuration (baseline migration + all deltas)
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
"apply once during provisioning" is migration semantics. The old
`SettingsBaselineSeed` also never actually ran on a real install: UserSpice's
install wizard creates `settings` row 1 before `composer seed:run` executes,
so the seed's "row already exists, skip" guard fired every time and silently
dropped every default it was supposed to write.

To check what a setting should be, read the migration — it is the source of
truth for a provisioned install.

### Step 5.2: Sample Data (Optional)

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

### Step 5.3: Configure Mailtrap.io

1. Go to **Dashboard → Email Server Settings**
2. Refer to the [Mailtrap.io installation guide](https://mailtrap.io) for
   SMTP credentials

## Step 6.0: Log In and Install Plugins

Continue to [Registry Installation](Registry-Installation#step-60-log-in-and-install-plugins)
to log in, install plugins, verify settings, and test the install — that
page's Step 7.0 covers local verification.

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
