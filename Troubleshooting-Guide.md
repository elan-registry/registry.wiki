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

### "Page not registered" Error

**Symptom**: Page displays error message "Page not registered in UserSpice".

**Causes**:

- Page file exists in codebase but not registered in UserSpice admin
- `$php_self` path doesn't match registration exactly
- Page registration has wrong file path

**Solutions**:

1. Verify page exists:

   ```bash
   ls -l app/cars/details.php
   ```

2. Check what `$php_self` value is:

   ```php
   <?php
   require_once '../../users/init.php';
   echo "Script path: " . $php_self;
   ?>
   ```

3. Register page in UserSpice admin:
   - Log in to admin panel
   - Go to Page Management
   - Add new page
   - **IMPORTANT**: Path must match `$php_self` exactly (e.g., `/app/cars/details.php`)

4. Verify registration:

   ```sql
   SELECT id, page, description FROM pages WHERE page LIKE '%details%';
   ```

---

### "Permission Denied" on Page You Should Access

**Symptom**: "You do not have permission to access this page" even though you're logged in.

**Causes**:

- User permission level doesn't match page requirement
- Page requires specific permission level not assigned
- User record has wrong permission value
- Browser cached old permission

**Solutions**:

1. Check your permission level:

   ```php
   <?php
   require_once 'users/init.php';
   if ($user->isLoggedIn()) {
       echo "Your permission level: " . $user->data()->permissions;
   }
   ?>
   ```

2. Check page requirement:

   ```sql
   SELECT id, page, permission_level FROM pages WHERE page = '/app/cars/details.php';
   ```

3. Check if user has permission assigned:

   ```sql
   SELECT id, username, permissions FROM users WHERE id = YOUR_USER_ID;
   ```

4. Assign permission if missing:

   ```sql
   UPDATE users SET permissions = 2 WHERE id = YOUR_USER_ID;
   ```

5. Clear browser cache and log out/back in

6. If still failing, check for feature-level permission checks in page:

   ```php
   if (!hasPerm([2])) {
       die('Admin access required');
   }
   ```

---

### Redirects to Login Constantly

**Symptom**: Even after logging in, redirected back to login page.

**Causes**:

- Session not persisting (cookie issue)
- Session timeout configured too short
- Cookie domain/path mismatch
- Remember-me cookie expired

**Solutions**:

1. Check session configuration:

   ```sql
   SELECT * FROM us_settings WHERE setting LIKE '%session%';
   ```

2. Verify session cookie settings in `users/init.php`:

   ```php
   // Should have these flags:
   'httponly' => true,
   'secure' => true,      // If HTTPS
   'samesite' => 'Lax',
   ```

3. Check if user is being remembered:

   ```php
   <?php
   require_once 'users/init.php';
   echo "Logged in: " . ($user->isLoggedIn() ? 'Yes' : 'No');
   echo "User ID: " . $user->data()->id;
   echo "Session ID: " . session_id();
   ?>
   ```

4. Look in browser DevTools → Application → Cookies for:
   - Session cookie exists
   - Domain matches site
   - Cookie not expired
   - HttpOnly flag set

5. Increase session timeout temporarily:

   ```sql
   UPDATE us_settings SET value = '86400' WHERE setting = 'session_timeout';
   -- 86400 = 24 hours
   ```

---

## Code and Logic Issues

### Server Variables Aren't Working

**Symptom**: `$_SERVER['HTTP_HOST']` is empty or undefined.

**Causes**:

- Accessing raw `$_SERVER` instead of validated globals
- init.php not included
- Validated global not available in current scope

**Solutions**:

1. Always include init.php first:

   ```php
   <?php
   require_once '../../users/init.php';  // MUST be first

   // Now use validated globals
   echo $current_url;
   echo $host;
   ?>
   ```

2. Use validated globals instead of raw $_SERVER:

   ```php
   // WRONG
   $url = $_SERVER['REQUEST_URI'];

   // RIGHT
   $url = $current_url;
   ```

3. Available validated globals (after init.php):
   - `$current_url` - Full URL with query string
   - `$current_origin` - scheme://host only
   - `$host` - Hostname without port
   - `$method` - Request method (GET, POST, etc)
   - `$is_https` - Boolean for HTTPS
   - `$remote_addr` - Client IP
   - `$request_uri` - Full URI with query string

---

### Database Query Returns Empty When It Shouldn't

**Symptom**: Query returns null/empty results even though data should exist.

**Causes**:

- Parameter value is wrong type (string vs int)
- SQL syntax error
- Column name misspelled
- Parameter not passed to query

**Solutions**:

1. Check parameter values:

   ```php
   $carId = Input::get('id');
   var_dump($carId);  // Should see the ID value

   // Cast to correct type
   $carId = (int) $carId;
   ```

2. Test query directly in MySQL:

   ```sql
   SELECT * FROM cars WHERE id = 45;
   ```

3. Verify column names:

   ```sql
   DESCRIBE cars;  -- Shows all column names
   ```

4. Check parameterized query syntax:

   ```php
   // WRONG - parameter not marked
   $db->query("SELECT * FROM cars WHERE id = $carId");

   // RIGHT - use ? placeholder
   $db->query("SELECT * FROM cars WHERE id = ?", [$carId]);
   ```

5. Log the query for debugging:

   ```php
   $carId = (int) Input::get('id');
   error_log("Looking for car ID: " . $carId);

   $result = $db->query(
       "SELECT * FROM cars WHERE id = ?",
       [$carId]
   );

   error_log("Found: " . ($result->first() ? 'Yes' : 'No'));
   ```

---

### Type Casting Errors: "Argument #3 must be of type int, string given"

**Symptom**: TypeError when passing database value to function that expects int.

**Causes**:

- PDO returns string by default for integer columns
- Function declares strict types but receives string
- Missing explicit type cast

**Solutions**:

1. Cast database values explicitly:

   ```php
   // WRONG
   $userId = $row->user_id;
   new Car($userId);  // TypeError: string given

   // RIGHT
   $userId = (int) $row->user_id;
   new Car($userId);  // OK
   ```

2. Use explicit casts for all database integer values:

   ```php
   $id = (int) $user->data()->id;
   $carId = (int) $row->car_id;
   $count = (int) $result->first()->total;
   ```

3. Check function signature:

   ```php
   // This function requires int type
   function Car($id: int) {
       // ...
   }

   // You must pass int, not string
   $car = new Car((int)$row->id);  // Correct
   ```

---

### CSRF Token Validation Fails

**Symptom**: "CSRF token validation failed" on form submission.

**Causes**:

- Token not included in form
- Token name doesn't match between generation and validation
- Session changed between form load and submission
- Browser doesn't support cookies

**Solutions**:

1. Verify token in form:

   ```php
   <form method="POST">
       <?= Token::generate('form_name') ?>  <!-- Token generated -->
       <input type="text" name="email">
       <button>Submit</button>
   </form>
   ```

2. Verify token validation in handler:

   ```php
   if ($_POST) {
       // Token name must match
       if (!Token::check('form_name')) {
           die('CSRF token failed');
       }
       // Safe to process
   }
   ```

3. Check token name matches exactly:

   ```php
   // Form
   <?= Token::generate('add_car') ?>

   // Handler
   Token::check('add_car');  // Must be exactly same
   ```

4. For AJAX, include token in header:

   ```php
   // In form:
   <input type="hidden" id="csrf" value="<?= Token::generate('ajax') ?>">

   // In JavaScript:
   fetch('/api/endpoint', {
       method: 'POST',
       headers: {
           'X-CSRF-Token': document.getElementById('csrf').value
       }
   });
   ```

5. Verify session exists:

   ```php
   if (session_id() === '') {
       die('Session not started');
   }
   ```

---

### Messages Don't Display

**Symptom**: Error/success messages set with `usError()` don't show on page.

**Causes**:

- `sessionValMessages()` not called
- Messages set after session destroyed
- Messages cleared before display
- Wrong message display function used

**Solutions**:

1. Always call sessionValMessages to display:

   ```php
   <?php
   usError('Something went wrong');
   usSuccess('Saved successfully');

   // Display messages on page
   sessionValMessages($errors, $successes, null);
   ?>
   ```

2. Set messages BEFORE displaying:

   ```php
   // WRONG - message set after display
   sessionValMessages($errors, $successes, null);
   usError('This won\'t show');

   // RIGHT - set message, then display
   usError('This will show');
   sessionValMessages($errors, $successes, null);
   ```

3. Verify template includes message display:

   ```php
   // Template should include div with id="usError" or "usSuccess"
   // Check usersc/templates/ElanRegistry/container_open.php
   ```

4. Use correct function names:

   ```php
   // CORRECT
   usError($msg);      // Sets error
   usSuccess($msg);    // Sets success
   sessionValMessages($errors, $successes, null);  // Displays

   // WRONG - deprecated
   display_errors($msgs);
   display_successes($msgs);
   ```

---

## API and Integration Issues

### Google Maps Not Displaying

**Symptom**: Maps don't load or show gray box with "Oops!" error.

**Causes**:

- Google Maps API key not set
- API key invalid or revoked
- Domain not whitelisted in Google Cloud console
- Billing not enabled
- API not enabled in Google Cloud project

**Solutions**:

1. Check if API key is set:

   ```sql
   SELECT value FROM us_settings WHERE setting = 'google_maps_api_key';
   ```

2. Set API key if missing:
   - Get key from Google Cloud Console
   - Go to UserSpice admin settings
   - Set "google_maps_api_key" value

3. Verify API is enabled in Google Cloud Console:
   - Go to APIs & Services
   - Search for "Maps JavaScript API"
   - Click Enable if not enabled

4. Check domain restriction:
   - Google Cloud Console → APIs & Services → Credentials
   - Click API key
   - Under "Application restrictions", should include your domain
   - Add domain if missing: `example.com` and `*.example.com`

5. Verify billing is enabled:
   - Google Cloud Console → Billing
   - Billing account attached to project

6. Check browser console for error messages:
   - Right-click → Inspect → Console tab
   - Look for messages like "AuthFailure" or "InvalidRequest"

---

## File Permission Issues

### Can't Upload Images

**Symptom**: "Unable to save image" or files missing from userimages directory.

**Causes**:

- userimages directory not writable by web server
- Wrong file permissions
- Disk full
- File size limit exceeded

**Solutions**:

1. Check directory permissions:

   ```bash
   ls -ld userimages/
   # Should show: drwxrwxr-x (owner and web server can write)
   ```

2. Set correct permissions:

   ```bash
   chmod 775 userimages/
   chown www-data:www-data userimages/  # Linux
   chown _www:_www userimages/           # macOS
   ```

3. Create subdirectories if needed:

   ```bash
   mkdir -p userimages/carID/
   chmod 775 userimages/carID/
   ```

4. Check disk space:

   ```bash
   df -h /path/to/web/root
   # If nearly full, delete old images or increase disk
   ```

5. Check file size limits:

   ```php
   <?php
   echo "Max upload size: " . ini_get('upload_max_filesize');
   echo "Max post size: " . ini_get('post_max_size');
   ?>
   ```

---

## Getting More Help

**If you still can't find the answer**:

1. Check repository documentation:
   - [PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/master/docs/development/PAGE_LOADING_FLOW.md) - Detailed initialization sequence
   - [ENVIRONMENT.md](https://github.com/elan-registry/registry/blob/master/docs/development/ENVIRONMENT.md) - Configuration guide
   - [CODING_STANDARDS.md](https://github.com/elan-registry/registry/blob/master/docs/development/CODING_STANDARDS.md) - Code quality standards

2. Search GitHub Issues:
   - [elanregistry issues](https://github.com/elan-registry/registry/issues)

3. Check UserSpice documentation:
   - [UserSpice Knowledge Base](https://userspice.com/kb/)

4. Check application logs:

   ```bash
   tail -f /var/log/apache2/error.log     # Apache error log
   tail -f /var/log/php-fpm/www.log       # PHP error log
   ```

---

**Last Updated**: 2026-08-16
**Applies to Versions**: v2.29.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Quick-Reference](Quick-Reference) | **Home**: [Home](Home)
