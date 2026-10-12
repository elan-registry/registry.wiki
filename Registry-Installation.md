# Registry Installation

This document covers the steps common to every installation of the Lotus
Elan Registry: installing UserSpice, laying the registry code on top, and
configuring the shared application settings. Once your environment is
running, continue to the development or production guide for the rest.

## Step 0.0: Security Considerations

Review these before you install anything — file permissions and key handling
are easiest to get right from the start, not retrofitted after launch.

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

## Prerequisites

- **Docker and Docker Compose v2.0.0 or later** — the only supported local
  environment for development
- **PHP 8.2.29+** (tested with PHP 8.2.29 CLI)
- **MySQL 8.0+**
- **Composer** for PHP dependency management
- **Node.js 20** (matches CI) — needed only for build tooling, linting, and
  the JavaScript/Playwright test suites, not to run the site itself
- **Web server** (Apache/Nginx) with `mod_rewrite` enabled (production only;
  Docker provides this for local development)
- **Git**
- A `mysql` CLI client on `$PATH` (used for SQL imports during database
  setup)

### API Keys and External Services

| Service | Required? | Purpose |
| --- | --- | --- |
| **Brevo (Sendinblue)** | Production only | Transactional email delivery (password resets, contact forms, notifications) — 300 emails/day free tier |
| **Cloudflare Turnstile** | Optional | Bot protection on login, registration, and password-reset forms. Omit both `TURNSTILE_*` keys to disable it |
| **Mailtrap.io** | Development only | Catches outgoing email in a local test inbox instead of sending it for real — see the development guide |
| **mock-brevo** | Optional (development) | Mock Brevo API service in Docker Compose for testing email integration code against the real API path without calling Brevo — see the development guide |

See [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md) for local database and Turnstile-testing
specifics (local server setup, `.env.test.local`, `cloudflared` tunnel for
testing the live Turnstile widget over HTTPS on localhost).

## Step 1.0: Install UserSpice Framework

The Elan Registry is built on top of UserSpice for user authentication and
management. Install UserSpice and get it running first:

1. **Download UserSpice**: Get UserSpice 6.1.7 from
   [userspice.com](https://userspice.com) or the
   [UserSpice releases on GitHub](https://github.com/mudmin/releases/). This
   guide is based on 6.1.7, the version the repository ships for local and
   test. Other versions may have different install instructions.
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

## Step 2.0: Install the Registry on Top of UserSpice

The registry code installs on top of the running UserSpice installation.
After copying the registry files, you will not be able to log in until
dependencies are installed (next: development or production guide).

```bash
# Navigate to your web server directory (where UserSpice is installed)
cd /path/to/your/webserver

# The directory already contains UserSpice, so clone to a temporary
# directory and merge (the /. form copies hidden files too — .htaccess,
# .env.example, .githooks, and the .git directory itself)
git clone https://github.com/elan-registry/registry.git temp_registry
cp -R temp_registry/. .
rm -rf temp_registry
```

To install a specific branch or tag instead of the default branch (for
example, to test an unreleased milestone), add `--branch <name>
--single-branch` to the clone command:

```bash
git clone --branch <branch-or-tag> --single-branch \
  https://github.com/elan-registry/registry.git temp_registry
```

**Important notes:**

- The registry ships its own copies of some UserSpice files (e.g.,
  `users/init.php` with `.env` loading) — overwriting them during the merge
  is expected and required
- `usersc/` holds the UserSpice customizations (custom classes, templates,
  overrides) and follows UserSpice's recommended override patterns

## Choose Your Path

Environment configuration, dependency installation, and database setup
differ for local development versus production. Continue to the guide that
matches your environment:

- **[Registry Installation: Development](Registry-Installation-Development)** —
  local `.env`, Mailtrap, sample data, local test suites
- **[Registry Installation: Production](Registry-Installation-Production)** —
  production `.env`, Brevo, Turnstile hooks, deployment

Both guides end with the same shared steps below — logging in as the master
account, installing plugins, verifying settings, and testing the install.
Come back to this page once your `.env` is configured, dependencies are
installed, and the database is migrated and seeded.

## Step 6.0: Log In and Install Plugins

### Step 6.1: Log In as the Master Account

Log in with the admin account created during the UserSpice installation
(Step 1.0). That account has `id = 1`, which `users/init.php` hardcodes as the
**master account** — every permission check (`hasPerm()`, `securePage()`,
plugin activation, the admin panel) grants it unconditional access
regardless of what rows exist in the `permissions` /
`user_permission_matches` tables.

### Step 6.2: Install and Activate Required Plugins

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
| **Hooker Plugin** | Custom hooks system for code injection points. Turnstile hooks require this plugin. An update may be sufficient. |
| **Brevo Sendinblue Plugin** | API-based email delivery (300 emails/day free) |

When finished, all four plugins should show **Active** in the Plugin Manager.

> The repository does ship the project's Turnstile hook **files**
> (`usersc/plugins/hooker/hooks/`) — the clone puts them in place, but they
> only take effect once the Hooker plugin itself is installed and the hooks
> are registered (see the development or production guide).
>
> **Note on spam protection:** Cloudflare Turnstile (v2.18.0+) is built into
> the registry code directly — it is not a UserSpice plugin and needs no
> separate installation, only the hooks registered and the `TURNSTILE_*`
> keys in `.env`.

See [Developer Tools](Developer-Tools) for optional developer-only plugins
(`db_explainer`, `ai_prompts`).

### Step 6.3: Verify Settings

`composer migrate` (Step 5.0 of the development or production guide) covers
what used to be a manual settings walkthrough: a dedicated settings-defaults
migration writes the application's general/registration/password settings
directly onto the `settings` row UserSpice's install wizard already created,
and `PageRegistrationSeed` registers every page's permissions into `pages`
and `permission_page_matches`. Confirm it produced the expected state before
moving on:

- [ ] **Admin → General Settings** shows `Lotus Elan Registry` as the site
      name and `customizer` as the active template
- [ ] **Admin → Manage Pages** lists every page the release ships, each with
      a permission level (not blank/unregistered)
- [ ] Log in as a non-admin (standard permission) account and confirm
      admin-only pages are inaccessible
- [ ] Registration and password-reset forms load without errors (confirms
      the password/registration defaults in `settings` are valid)

If a setting looks wrong, check the
[settings-defaults migration](https://github.com/elan-registry/registry/tree/main/database/migrations)
(the `UpdateSettingsBaselineDefaults` migration, most recently modified for
issue #1679) rather than editing the `settings` table by hand — that
migration is the sole source of truth for these values. It updates the
`settings` row UserSpice's install wizard already created, and creates that
row itself when provisioning without the wizard (`scripts/provision-schema.sh`),
so both install shapes end up identical.

The settings migration is the source of truth for configuration defaults.
Seeds populate plugins and page registrations. If you add plugins or pages
after provisioning, run `composer seed:run` again. The command is safe to
repeat.

## Step 7.0: Verification and Testing

How you verify the install depends on whether you followed the development
or production guide.

**Local development:**

```bash
# Unit tests — mocked, no database, <30s
composer test:quick

# Full local Playwright suite (requires a local server at http://localhost:8001)
npm run playwright:test

# Targeted local suites
npm run playwright:security   # Security tests
npm run playwright:maps       # Maps & charts (self-hosted MapLibre GL, no API keys)
npm run playwright:csp        # Content Security Policy validation
```

`npm test` (no arguments) prints a summary of all available test commands,
including which need `TEST_USERNAME`/`TEST_PASSWORD` in `.env.local`. See
[TESTING.md](https://github.com/elan-registry/registry/blob/main/docs/testing/TESTING.md) for the full tier breakdown.

**Production (after deployment):**

```bash
# Smoke test public pages against a live deployment
npm run test:e2e:test         # test.elanregistry.org
npm run test:e2e              # elanregistry.org
```

See
[Database Migrations and Deployment](Database-Migrations-and-Deployment)
for the deployment sequence itself (git push, post-receive hook, migration
failure recovery) — this step only covers testing the result.

**Manual checks (either environment):**

- [ ] Log in and out with the admin account from Step 1.0 (the master account)
- [ ] Turnstile challenge appears on login, registration, and forgot-password
      forms (if enabled)
- [ ] Contact forms send mail (check Mailtrap in development, or the
      configured Brevo sender in production)
- [ ] Car registration, editing, and image upload work end-to-end
- [ ] Navigation menus render (see the [Troubleshooting Guide](Troubleshooting-Guide) if not)
- [ ] Version information displays correctly in the footer (production)

## Next Steps

- [Registry Installation: Development](Registry-Installation-Development) —
  finish setup for local development
- [Registry Installation: Production](Registry-Installation-Production) —
  finish setup for a production deployment
- [Troubleshooting Guide](Troubleshooting-Guide) — common installation
  problems

## References

- [UserSpice Documentation](https://userspice.com)
- [phpdotenv Documentation](https://github.com/vlucas/phpdotenv)
- [Cloudflare Turnstile Documentation](https://developers.cloudflare.com/turnstile/)
- [Environment Configuration Guide](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md)
- [Email System Guide](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
- [Deployment Guide](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)
- [Development Guidelines](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)

---

**Last Updated**: 2026-09-27
**Applies to Versions**: v2.30.3+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) | **Home**: [Home](Home) | **Next**: [Registry Installation: Development](Registry-Installation-Development)
