# Registry Installation

This document covers the steps common to every installation of the Lotus
Elan Registry: installing UserSpice, laying the registry code on top, and
configuring the shared application settings. Once your environment is
running, continue to the development or production guide for the rest.

> **Note:** This installation guide is currently being rewritten for
> Elan Registry v2.29.1 and may not yet reflect every recent change.

## Prerequisites

- **PHP 8.2.29+** (tested with PHP 8.2.29 CLI)
- **MySQL 8.0+**
- **Composer** for PHP dependency management
- **Node.js 20** (matches CI) — needed only for build tooling, linting, and
  the JavaScript/Playwright test suites, not to run the site itself
- **Web server** (Apache/Nginx) with `mod_rewrite` enabled
- **Git**
- A `mysql` CLI client on `$PATH` (used for SQL imports during database
  setup)

### API Keys and External Services

| Service | Required? | Purpose |
| --- | --- | --- |
| **Brevo (Sendinblue)** | Production only | Transactional email delivery (password resets, contact forms, notifications) — 300 emails/day free tier |
| **Cloudflare Turnstile** | Optional | Bot protection on login, registration, and password-reset forms. Omit both `TURNSTILE_*` keys to disable it |
| **Mailtrap.io** | Development only | Catches outgoing email in a local test inbox instead of sending it for real — see the development guide |

See [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md) for local database and Turnstile-testing
specifics (local server setup, `.env.test.local`, `cloudflared` tunnel for
testing the live Turnstile widget over HTTPS on localhost).

## Step 1.0: Install UserSpice Framework

The Elan Registry is built on top of UserSpice for user authentication and
management. Install UserSpice and get it running first:

1. **Download UserSpice**: Get UserSpice 6.1.4 from
   [userspice.com](https://userspice.com) or the
   [UserSpice releases on GitHub](https://github.com/mudmin/releases/). This
   guide is based on 6.1.4 — other versions may have different install
   instructions.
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
account, installing plugins, and configuring general settings. Come back to
this page once your `.env` is configured, dependencies are installed, and
the database is migrated and seeded.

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
| **Hooker Plugin** | Custom hooks system for code injection points (required for Turnstile hooks; may only require an update) |
| **Brevo Sendinblue Plugin** | API-based email delivery, replacing PHP mail() (300 emails/day free) |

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

### Step 6.3: Required Manual Settings

> **Review before accepting:** the values below (including the password and
> registration settings) are the maintainer's recommended/tested defaults,
> not requirements. Review each one and adjust to match your own security
> and registration policy before moving on.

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

### Step 6.4: Register Page Permissions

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

**Last Updated**: 2026-08-16
**Applies to Versions**: v2.29.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) | **Home**: [Home](Home) | **Next**: [Registry Installation: Development](Registry-Installation-Development)
