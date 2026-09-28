# Registry Installation: Development

Continues from [Registry Installation](Registry-Installation) after UserSpice
and the registry code are in place. Covers `.env` for local development,
installing dependencies, database setup, sample data, and local test suites.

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
locally. This is the simple default for most development work. For testing the actual Brevo API integration code, mock-brevo runs as an optional Docker Compose service. See [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md) for setup and use cases. See [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md) for `.env.test.local` and the
`cloudflared` tunnel needed to test the live Turnstile widget over HTTPS on
localhost.

### Step 3.3: The Other Two Env Files

A development checkout can have two more env files. Each is read by a
different tool, and none of them overrides `.env`:

- **`.env.local`** — read only by Playwright (browser tests). Holds the
  `E2E_*` test-account credentials, `PLAYWRIGHT_BASE_URL` and
  `CAR_ID_STANDARD`. The app never reads it, so don't put database or other
  app settings there — they belong in `.env`.
- **`.env.test.local`** — read only by the PHP integration tests. It points at a
  separate, disposable test database. Copy it from `.env.test.local.sample`.

Which tool reads which file, and why they stay separate:
[ENVIRONMENT.md — Which File Is Read by What](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md#which-file-is-read-by-what).

**Image and other app config:** limits like max photos per car, upload size,
and transfer-request expiry are **not** `.env` values — they're checked-in
PHP constants in `usersc/includes/config.php` (e.g. `ELAN_IMAGE_MAX`,
`ELAN_IMAGE_UPLOAD_MAX_SIZE`, `TRANSFER_REQUEST_EXPIRY_DAYS`). Review that
file directly if you need to change a value. No admin UI or `.env` key controls
these settings.

## Step 3.4: Start the Docker Stack

The repository provides a Docker Compose stack that runs PHP, MySQL, phpMyAdmin, and optional services. Start it before installing dependencies or running tests.

```bash
docker compose up -d
```

The app runs at `http://localhost:${APP_HOST_PORT:-8001}` (default `http://localhost:8001`). phpMyAdmin runs at `http://localhost:${PMA_HOST_PORT:-8081}` (default `http://localhost:8081`).

For full details on ports, services, and multi-checkout setups, see [ENVIRONMENT.md — Docker Dev Environment](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md#docker-dev-environment).

## Step 4.0: Install Dependencies

All PHP dependencies are managed by a single root `composer.json` — there is
no separate `usersc/` composer install. Run Composer in the app container. The
container has no Node.js or git, so run npm and the git-hooks setup on the host.

```bash
# Runtime + dev tools (PHPUnit, PHPStan)
docker compose exec -u www-data app composer install

# Node dependencies (build tooling, ESLint, Playwright tests)
npm install
npm run build                   # Required: the frontend is build output

# Pre-commit quality checks (recommended)
./scripts/setup-git-hooks.sh
```

If setup fails, see the [Troubleshooting Guide](Troubleshooting-Guide).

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

Prerequisites: `.env` configured (Step 3.0), Docker stack running (Step 3.4), dependencies installed (Step 4.0).

```bash
# ElanRegistry schema and configuration (baseline migration + all deltas)
docker compose exec -u www-data app composer migrate

# Reference data (all seeds, idempotent)
docker compose exec -u www-data app composer seed:run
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

**Migrations apply configuration. Seeds do not.** Step 5.0's `composer migrate`
applies these settings:

| Migration | Applies |
| --- | --- |
| `UpdateSettingsBaselineDefaults` | ElanRegistry `settings` defaults — the single row UserSpice reads on every page load, including `elan_image_max` |
| `RegisterNoownerAccount` | The `noowner` system account (GDPR reassignment target) |
| `RegisterBaselinePermissions` | Permission tiers 1/2/3 (User, Administrator, Editor) |

To check what a setting should be, read the migration — it is the source of
truth for a provisioned install.

### Step 5.2: Sample Data (Optional)

**✅ Safe to run multiple times.** Adds a sample user and car for testing and
demonstration:

```bash
docker compose exec -u www-data app mysql -h db -u [DB_USER from .env] -p \
  -D [DB_NAME from .env] < database/4-sample-data.sql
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

### Step 5.3: Configure Email (Mailtrap or mock-brevo)

**Option A: Mailtrap (Simple—Recommended for most work)**

1. Go to **Dashboard → Email Server Settings** at [Mailtrap.io](https://mailtrap.io)
2. Copy the SMTP credentials
3. In the registry admin panel, go to **Admin → Plugins**
4. Deactivate the Brevo plugin
5. Go to **Admin → Settings → Email** and update the SMTP settings with your Mailtrap credentials

This path tests UserSpice's native email system (the default for local development). It does not exercise the Brevo HTTP API integration.

**Option B: mock-brevo (Advanced—When testing Brevo integration code)**

The Docker stack includes mock-brevo as an optional service. When you need to test code that calls the actual Brevo API (reconciliation, suppression sync, webhooks), mock-brevo provides a local sandbox.

**Setup:**
1. Set `US_ENVIRONMENT=development` and `BREVO_API_HOST=http://mock-brevo:8080/v3` in `.env`
2. Start the stack with `docker compose up -d`
3. Keep the Brevo plugin active in the admin panel

For details on which code paths use mock-brevo and how to inspect what was sent, see [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md#option-b-mock-brevo-advancedwhen-testing-the-brevo-integration-itself).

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

**Last Updated**: 2026-09-27
**Applies to Versions**: v2.30.3+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Registry Installation](Registry-Installation) | **Home**: [Home](Home) | **Next**: [Developer Tools](Developer-Tools)
