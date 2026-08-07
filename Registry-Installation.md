# Registry Installation

This document provides step-by-step instructions for setting up the
Lotus Elan Registry application on your server.

WARNING:  This is out of date and is being rewritten for UserSpice 6.1.4 and Elan Registry > v2.29.x

## Prerequisites

- **PHP 8.2.29+** required (tested with PHP 8.2.29 CLI built Jul 11 2025)
- MySQL 8.0+
- Composer for dependency management
- Web server (Apache/Nginx) with mod_rewrite enabled
- Git for version control

**PHP Version Notes:**

- Minimum: PHP 8.1 (basic functionality)
- Recommended: PHP 8.2.29+ (full compatibility and PHPUnit 12 support)
- Development Environment: PHP 8.2.29 (cli) verified working

### Required API Keys and External Services

The Elan Registry requires several API keys for full functionality:

**Essential for Core Features:**

- **Google Maps API Key** - Required for map displays on car detail
  pages and statistics
- **Cloudflare Turnstile Site Key + Secret Key** - Required for bot
  protection on login, registration, and password-reset forms
  - Obtain from [Cloudflare Dashboard → Turnstile](https://dash.cloudflare.com/?to=/:account/turnstile)
  - Free tier available; no billing required for low-traffic sites

**Optional Services:**

- **Brevo/Sendinblue API Key** - For email delivery (300 emails/day
  free tier)
  - Alternative: Standard SMTP configuration can be used instead

**Development vs Production:**

- **Development**: API keys can be stored in environment variables for
  testing
- **Production**: Google Maps API key stored in the database settings
  table; Turnstile keys stored in `.env`

### Email Service Requirements

**Development Environment:**

- **Mailtrap.io account** (recommended) - Free service for email
  testing without sending real emails

**Production Environment (choose one):**

- **Brevo/Sendinblue account** with API credentials (300 emails/day free tier)
- **Alternative**: Any SMTP service (Gmail, SendGrid, AWS SES, etc.)
- **Standard SMTP** configuration supported

## Installation Steps

### 1. Install UserSpice Framework

The Elan Registry is built on top of UserSpice for user authentication and management.

1. **Download UserSpice**: Visit [https://userspice.com](https://userspice.com)
   and download the latest stable release
2. **Extract and Setup**: Extract UserSpice to your web server
   directory
3. **Database Configuration**: Follow UserSpice installation wizard to
   configure database connection
4. **Initial Setup**: Complete the UserSpice installation process and
   create an admin account
5. **Verify Installation**: Ensure UserSpice is working correctly
   before proceeding
6. **Get API Key**: Get and Install an API key.  Navigate to the
   General Settings Tab

#### Required UserSpice Plugins

After completing the base UserSpice installation, install and activate
these required plugins:

**Required Plugins:**

- **`Auto Assign Usernames`** - Hides username field and auto-assigns
  usernames on registration
- **`getSettings Function`** - Provides global settings access via
  `getSettings()` function
- **`hooker`** - Custom hooks system for code injection points

**Optional Plugins:**

- **`Brevo Sendinblue`** - API-based email delivery replacing phpmailer
  (300 emails/day free)
  - **Note**: Requires Brevo/Sendinblue account and API credentials
  - **Alternative**: Standard SMTP configuration can be used instead

> **Note on spam protection:** The registry uses Cloudflare Turnstile
> for bot protection (v2.18.0+). Turnstile is built into the registry
> code — no separate UserSpice plugin is needed.

**Plugin Installation and Activation:**

1. **Install and activate required plugins** through UserSpice Admin
   Panel → Plugin Manager:
   - **`Auto Assign Usernames`**
   - **`getSettings Function`**
   - **`hooker`**

2. **Optional plugins** can be installed and activated later as needed:
   - **`Brevo Sendinblue`** - Install and activate if you want
     API-based email delivery

**Correct Plugin Status:**

- ✅ **Auto Assign Usernames** - Active
- ✅ **getSettings Function** - Active
- ✅ **Hooker Plugin** - Active
- ❌ **Brevo Sendinblue** - Inactive (optional for email delivery)

### 2. Clone the Elan Registry Repository

The registry code sits on top of UserSpice without overwriting core
UserSpice files. After cloning the registry, you will not be able to
login until step 3, Configure Environment Variables, is complete.

```bash
# Navigate to your web server directory (where UserSpice is installed)
cd /path/to/your/webserver

# Since directory contains UserSpice, clone to temporary directory and merge
git clone https://github.com/elan-registry/registry.git temp_registry
cp -r temp_registry/* .
rm -rf temp_registry
```

**Important Notes:**

- The registry code is mostly contained in its own directory structure
- The `usersc/` directory adds to the base UserSpice installation but
  does not overwrite core files
- All customizations follow UserSpice's recommended override patterns

### 3. Configure Environment Variables

The application uses `vlucas/phpdotenv` to load a plaintext `.env` file
at boot. The `.env` file must exist and be readable before the site boots.

#### Create `.env`

Create `.env` in the site root (the same directory as `z_us_root.php`):

```bash
# Create .env with required variables
cat > .env <<'EOF'
DB_HOST=localhost
DB_USER=your_database_username
DB_PASS=your_database_password
DB_NAME=your_database_name
TURNSTILE_SITE_KEY=your_cloudflare_turnstile_site_key
TURNSTILE_SECRET_KEY=your_cloudflare_turnstile_secret_key
EOF

# Restrict file permissions — readable by web server only
chmod 600 .env
chown www-data:www-data .env
```

#### Required Environment Variables

- **Database Configuration**:
  - `DB_HOST` — Database server hostname or IP
  - `DB_USER` — Database username
  - `DB_PASS` — Database password
  - `DB_NAME` — Database name
- **Turnstile Bot Protection** (required — obtain from Cloudflare Dashboard → Turnstile):
  - `TURNSTILE_SITE_KEY` — Cloudflare Turnstile site key
  - `TURNSTILE_SECRET_KEY` — Cloudflare Turnstile secret key

#### Security Notes

- `.env` must never be committed to version control (it is in `.gitignore`)
- `.htaccess` blocks web access to `.env` files at the server level
- `chmod 600` ensures only the file owner (web server process) can read it
- Do not store Google Maps API keys in `.env` — they are stored in the
  database settings table after the database is configured

### 4. Install Dependencies

The project uses a **dual composer setup**:

- **Root `composer.json`**: Development dependencies only (PHPUnit, PHPStan) —
  not needed on production servers
- **`usersc/composer.json`**: Application runtime dependencies (`vlucas/phpdotenv`) —
  required on all servers

#### Production Servers

Only `usersc/` requires a composer install on production and test servers:

```bash
cd usersc && composer install --no-dev --optimize-autoloader && cd ..
```

This installs `vlucas/phpdotenv`, which must be present before the site boots.

#### Development Environment

```bash
# Install root dependencies (dev tools: PHPUnit, PHPStan)
composer install

# Install usersc dependencies (runtime: phpdotenv)
cd usersc && composer install && cd ..
```

**Application Runtime Dependencies (`usersc/vendor/`):**

- `vlucas/phpdotenv` — Plaintext `.env` loader

**Development-Only Dependencies (root `vendor/`):**

- `phpunit/phpunit` — Unit testing framework (requires PHP 8.3+)
- `phpstan/phpstan` — Static analysis tool for code quality

#### 4.1 Test Login

Test to verify you can log in to UserSpice. There may be errors on the page
until the database setup (step 5) is complete.

#### 4.2 Database Migrations (Phinx)

The project uses Phinx for schema migrations. After cloning and running the initial SQL seed:

```bash
# Check migration status
composer migrate:status

# Apply all pending migrations
composer migrate
```

Migration files are in `database/migrations/`. Each file is named with a timestamp prefix (e.g., `20260711000000_drop_car_user_tables.php`). Never edit migration files after they've been applied to any environment.

### 5. Database Setup

The Elan Registry database setup consists of 4 SQL scripts that must
be run in sequence:

1. **1-schema.sql** - Core database structure (required)
2. **2-reference-data.sql** - Country and factory data (required)
3. **3-configuration.sql** - Settings and menus (required)
4. **4-sample-data.sql** - Test user and car (optional, dev/test only)

#### Script Re-execution Safety

**⚠️ IMPORTANT:** The database installation scripts have different
safety levels for re-execution:

- **1-schema.sql**: ❌ **NOT SAFE** - Will fail if run multiple times.
  Creates tables, indexes, and triggers that cannot be recreated if
  they already exist. Only run once on initial setup.
- **2-reference-data.sql**: ✅ **SAFE** - Uses `ON DUPLICATE KEY UPDATE`
  to safely update existing records. Can be run multiple times.
- **3-configuration.sql**: ✅ **SAFE** - Uses `ON DUPLICATE KEY UPDATE`
  and conditional logic. Can be run multiple times to update settings.
- **4-sample-data.sql**: ✅ **SAFE** - Uses `ON DUPLICATE KEY UPDATE`.
  Can be run multiple times (development/testing only).

**Recommendation**: Run scripts in order (1 → 2 → 3 → 4). Only script
1 (schema) must be run exactly once. Scripts 2, 3, and 4 can be safely
re-run to update data or fix configuration issues.

#### Step 1: Core Database Schema

**⚠️ WARNING: This script is NOT safe to run multiple times. It will
fail if tables already exist.**

Run the schema script to transform your UserSpice installation into an
Elan Registry database:

```bash
# Import core database schema (creates 8 custom tables + enhances profiles/settings)
mysql -u username -p database_name < database/1-schema.sql
```

**What this creates:**

- **8 new tables**: cars, cars_hist, car_user, car_user_hist,
  car_transfer_requests, country, elan_factory_info, fix_script_runs
- **Enhanced profiles**: Adds 6 geographic columns (city, state,
  country, lat, lon, website)
- **Enhanced settings**: Adds 33 Elan Registry configuration
  columns
- **Audit triggers**: Automatic change tracking for cars table
- **Foreign keys**: Data integrity constraints

**Note**: If you need to re-run this script, you must first drop the
Elan Registry tables or restore from a UserSpice-only backup.

#### Step 2: Reference Data Import

**✅ SAFE: This script can be run multiple times safely.**

Import complete country and factory production reference data:

```bash
# Import reference data (249 countries + 9,762 factory records)
mysql -u username -p database_name < database/2-reference-data.sql
```

**What this includes:**

- **Complete country list**: All 249 ISO countries
- **Factory production data**: 9,762 Lotus Elan factory build records
- **Script tracking**: Records execution in fix_script_runs table

#### Step 3: Configuration Settings

**✅ SAFE: This script can be run multiple times safely.**

Apply essential Elan Registry configuration settings:

```bash
# Apply essential configuration (settings, permissions, pages, menus, CDN resources)
mysql -u username -p database_name < database/3-configuration.sql
```

**What this configures:**

- **Site branding**: Lotus Elan Registry name and copyright
- **User management**: Auto-assign usernames, enhanced permissions
- **CDN resources**: 13 external library configurations (jQuery,
  Bootstrap, Chart.js, DataTables, etc.)
- **Image settings**: Upload limits (3 MB), display sizes, thumbnail
  breakpoints
- **SPAM protection**: Cleanup system with safe defaults (disabled by
  default)
- **Template setup**: ElanRegistry template configuration
- **Editor permission**: Additional permission level between User and
  Administrator
- **Page permissions**: Security configuration for all registry pages
- **Menu system**: Complete navigation menu structure (Classic Menu
  system)

**⚠️ IMPORTANT:** Some settings require manual configuration after
installation:

- **Google Maps API Key**: Required for map displays
- **Admin Emails**: Update `elan_admin_emails` setting with actual
  administrator emails
- **Brevo/Sendinblue API credentials**: If using the email plugin
  (optional)

#### Step 4: Sample Data (Optional - Development/Testing Only)

**✅ SAFE: This script can be run multiple times safely.**

Add a sample user and car for testing and demonstration:

```bash
# Add sample user with profile, car, and complete history (optional)
mysql -u username -p database_name < database/4-sample-data.sql
```

**⚠️ DEVELOPMENT/TESTING ONLY**: Do not run this script in production
environments.

**What this creates:**

- **Sample user account**: `sample_user` with email
  `sample@elanregistry.org`
- **Default password**: `password123` (⚠️ change after first login!)
- **Complete profile**: Portland, Oregon location with coordinates
  (45.51, -122.68)
- **Sample car**: 1973 Lotus Elan S4 SE FHC (Chassis: 45/0123A)
  - Complete restoration story with detailed comments
  - 3 sample car images (from existing image library)
  - Full ownership and history records
- **Standard permissions**: User-level access (can register/edit cars,
  cannot access admin features)
- **Ready for testing**: Email verified and account active

**Use for testing:**

- Car registration, editing, and viewing workflows
- Car image display and management functionality
- Car ownership and sharing features between users
- Location-based features and mapping
- User permission restrictions and access control
- Contact forms and owner communication features
- Audit trail and history tracking

#### Step 5: Register Turnstile Hooks

Register the five Cloudflare Turnstile hooks via the seed script:

```bash
mysql -u username -p database_name < database/seed-turnstile-hooks.sql
```

This registers the hooks that activate Turnstile on login, registration,
and password-reset forms. The script uses `INSERT IGNORE` and is safe
to re-run.

Alternatively, add the five hooks manually via Admin → Plugin Manager →
Hooker → Configure:

| Page | Position | Hook file |
| ---- | -------- | --------- |
| `login.php` | `form` | `hooks/login_form_turnstile.php` |
| `login.php` | `post` | `hooks/post_turnstile.php` |
| `join.php` | `form` | `hooks/join_form_turnstile.php` |
| `joinAttempt` | `body` | `hooks/post_turnstile.php` |
| `forgot_password.php` | `post` | `hooks/post_turnstile.php` |

#### Manual Configuration

##### A. Email Settings

- SMTP configuration for transactional emails
- **Brevo Sendinblue API configuration** (requires account signup and
  API credentials)
- **Development**: Mailtrap.io recommended for email testing
- **Production**: Brevo Sendinblue optional - other mail services can
  be used

- Configure UserSpice page permissions for all registry pages

## Post-Installation Configuration

### 1. Testing and Verification

Run the comprehensive test suite to verify installation:

```bash
# Install Node.js dependencies for testing
npm install

# Run all tests
npm test

# Run specific test suites
npm run test:security      # Security validation tests
npm run test:functionality # Core functionality tests
npm run test:navigation    # Navigation and redirects
npm run test:csp           # Content Security Policy validation

# Run PHP security tests
vendor/bin/phpunit tests/
```

### 2. Content Security Policy (CSP)

The application includes comprehensive CSP headers. Verify CSP configuration:

```bash
# Validate CSP policy
php tests/validate-csp-policy.php

# Test CSP compliance
npm run test:csp
```

## Production Deployment

### Deployment Steps

1. **Stage `.env` before pushing** — create or update `.env` on the server
   with all required variables (see step 3 above) before running `git push`.
   This ensures database access is maintained immediately after the push:

   ```bash
   chmod 600 .env
   ```

2. **Push the code** — deploy as normal (e.g., `git push prod main`).

3. **Install production dependencies immediately after pushing**:

   ```bash
   cd usersc && composer install --no-dev --optimize-autoloader && cd ..
   ```

   Only `usersc/` requires this. The root `composer.json` is for dev tools
   and is not needed on production servers.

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
   - Configure proper domain restrictions on Google Maps keys
   - Configure Turnstile domain allowlist in Cloudflare Dashboard
   - Monitor API usage and set quotas

### Deployment Verification Checklist

After deployment, verify the following:

- [ ] Google Maps display correctly on all pages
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
   - Ensure all required variables (`DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`,
     `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`) are present and non-empty
   - Verify `usersc/vendor/vlucas/phpdotenv` exists (run `composer install` in `usersc/`)

2. **Database Connection Issues**:

   - Verify credentials in `.env` match the database server configuration
   - Check database server accessibility and user permissions

3. **Turnstile Not Appearing**:

   - Verify `TURNSTILE_SITE_KEY` is set in `.env`
   - Verify Turnstile hooks are registered (step 5 above) and the Hooker plugin is active
   - Check that the Cloudflare Turnstile domain allowlist includes your domain
   - Verify cURL is enabled in PHP (`php -m | grep curl`)

4. **Google Maps Issues**:

   - Verify API keys are correctly set in environment
   - Check Google Cloud Console for domain/API restrictions
   - Ensure billing is enabled for Google Cloud project

5. **Menu Navigation Issues**:
   - The ElanRegistry template uses the Classic Menu system (`menus`
     table)
   - If navigation menus are missing, verify the menu table is
     populated:

     ```sql
     SELECT COUNT(*) FROM menus; -- Should be ~33 items
     ```

   - Menu permissions are configured via `groups_menus` table

6. **Permission Issues**:
   - Verify UserSpice page permissions are configured
   - Check that all registry pages are accessible to appropriate users

### Debug Environment Loading

```php
// Check if variables loaded
if (getenv('DB_HOST') === false) {
    error_log('Environment variables not loaded');
}
```

## Support

For installation support or questions:

- Review documentation in this repository
- Check GitHub issues for known problems and solutions
- Visit [elanregistry.org](https://elanregistry.org) for live example

## References

- [UserSpice Documentation](https://userspice.com)
- [phpdotenv Documentation](https://github.com/vlucas/phpdotenv)
- [Cloudflare Turnstile Documentation](https://developers.cloudflare.com/turnstile/)
- [Google Maps API Documentation](https://developers.google.com/maps/documentation)
- [Environment Configuration Guide](ENVIRONMENT.md)
- [Development Guidelines](../../CLAUDE.md)

---

**Last Updated**: 2026-04-24
**Applies to Versions**: v2.18.0+
**Content-Review-Status**: Current

**Previous**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) | **Home**: [Home](Home) | **Next**: [Understanding the Page Framework](Understanding-the-Page-Framework)
