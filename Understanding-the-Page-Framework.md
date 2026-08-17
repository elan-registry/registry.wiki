# Understanding the Page Framework

> **Last Updated**: 2026-07-01 | **Applies to**: v2.25.3+ | **UserSpice Version**: 6.x.x

This page explains how UserSpice pages initialize, load, and render. Understanding this is essential for working with Elan Registry pages.

## The Standard Page Pattern

Every protected page in Elan Registry follows the same pattern:

```php
<?php
// 1. INITIALIZATION - Load UserSpice and initialization
require_once '../../users/init.php';

// 2. TEMPLATE SETUP - Prepare template system
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// 3. SECURITY CHECK - Verify user has access
if (!securePage($php_self)) {
    die();
}

// 4. PAGE LOGIC - Your application code here
$carId = Input::get('id');
$car = new Car($carId);
$carData = $car->data();

?>

<!-- 5. PAGE CONTENT - HTML output -->
<div class="page-content">
  <!-- Your page HTML -->
</div>

<?php
// 6. TEMPLATE FOOTER - Close template and include API client
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

## Three Essential Components

### 1. Initialization: `users/init.php`

**Purpose**: Set up UserSpice framework, database, sessions, and globals

**What It Does** (in order):

1. Configures secure session cookie parameters (HttpOnly, Secure, SameSite)
2. Starts PHP session
3. Determines application root dynamically
4. Loads custom class autoloader
5. Loads environment variables (phpdotenv)
6. Sets database configuration from `.env` file
7. Loads UserSpice helper functions
8. Checks remember-me cookies and restores sessions
9. Verifies user email status (if email verification required)
10. Includes security initialization (`users/includes/loader.php`)

**Globals Available After init.php**:

| Global | Type | Description |
| -------- | ------ | ------------- |
| `$db` | `DB` | Database singleton for queries |
| `$user` | `User` | UserSpice user object |
| `$settings` | `array` | Application settings from database |
| `$abs_us_root` | `string` | Absolute filesystem path to root |
| `$us_url_root` | `string` | Relative URL path to root (usually `/`) |
| `$php_self` | `string` | Current script path (e.g., `/app/cars/details.php`) |

**Server Globals Available** (v2.15.0+):

```php
// After init.php, these server globals are validated and available:
$scheme              // 'http' or 'https'
$is_https            // boolean
$host                // hostname without port
$method              // 'GET', 'POST', 'PUT', etc
$request_uri         // Full URI with query string
$current_url         // Full URL (scheme://host/path?query)
$current_origin      // Just scheme://host
$php_self            // Script path
$referer             // HTTP referer (user-controlled)
$user_agent          // Sanitized user agent
$remote_addr         // Client IP address
```

### 2. Template Preparation: `users/includes/template/prep.php`

**Purpose**: Initialize UserSpice template system

**What It Does**:

- Loads template configuration
- Sets up template variables
- Initializes navigation menu
- Sets up error message displays
- Prepares page metadata

**Output**: Page is wrapped with template header/footer automatically

### 3. Security Check: `securePage($php_self)`

**Purpose**: Verify user has access to the page

**What It Checks**:

1. Is user logged in? (redirects to login if not)
2. Is page registered in UserSpice? (must exist in database)
3. Does user have required permission? (shows forbidden if denied)

**Returns**: `true` if access granted, `false` if denied

**Critical Rule**: Always call this immediately after template prep, before any page logic

**Example**:

```php
if (!securePage($php_self)) {
    die();  // Stop page execution
}
```

## What Happens in `users/init.php` - Phase by Phase

### Phase 1: Session Configuration

```php
// Set secure cookie defaults for this session
session_set_cookie_params([
    'secure'   => (bool)($_SERVER['HTTPS'] ?? false),
    'httponly' => true,
    'samesite' => 'Lax',
]);

// Start session
session_start();
```

### Phase 2: Root Path Resolution

```php
// Determine application root from z_us_root.php
// This allows pages at any directory depth to find resources
require_once $abs_us_root . $us_url_root . 'z_us_root.php';

// Now available:
// $abs_us_root - Filesystem path: /var/www/elanregistry
// $us_url_root - URL path: /
```

### Phase 3: Class Autoloader

```php
// Load custom class autoloader
require_once $abs_us_root . $us_url_root . 'usersc/classes/class.autoloader.php';

// Now all classes are auto-loaded:
// - UserSpice classes (User, DB, Token, etc)
// - Custom classes (Car, Owner, etc)
// - Exception classes
```

### Phase 4: Environment & Database

```php
// Load environment variables from .env file
\Dotenv\Dotenv::createImmutable($abs_us_root . $us_url_root)->safeLoad();

// Configure database from environment
$config = new \Gumlet\Config\Config([
    'database' => [
        'driver'   => getenv('DATABASE_DRIVER'),
        'host'     => getenv('DB_HOST'),
        'database' => getenv('DB_NAME'),
        'username' => getenv('DB_USER'),
        'password' => getenv('DB_PASS'),
        'charset'  => 'utf8mb4',
    ]
]);

// Get database singleton
$db = DB::getInstance();
```

### Phase 5: UserSpice Initialization

```php
// Load UserSpice helper functions
require_once $abs_us_root . $us_url_root . 'users/helpers/helpers.php';

// Initialize user object (loads current user or guest)
$user = new User();

// Load application settings from database
$settings = $db->query("SELECT * FROM us_settings")->results();
```

### Phase 6: Session Restoration

```php
// Check for remember-me cookie
if (isset($_COOKIE['remember_me'])) {
    $user->restoreSession();
}
```

### Phase 7: Security Initialization

```php
// Final security setup (security headers, IP checks, etc)
require_once $abs_us_root . $us_url_root . 'users/includes/loader.php';
```

## Path Management: `z_us_root.php`

**Purpose**: Dynamically find application root from any directory depth

**What It Does**:

1. Looks for `composer.json` to determine project root
2. Calculates filesystem path and URL path
3. Makes these available as `$abs_us_root` and `$us_url_root`

**Output Variables**:

```php
$abs_us_root    // Absolute path: /var/www/elanregistry
$us_url_root    // Relative URL: /  (or /subdir/ if in subdirectory)
```

**Usage**: Include at very beginning of any file that needs root path

```php
require_once $abs_us_root . $us_url_root . 'z_us_root.php';
```

### When to Update `z_us_root.php`

The `$path` array in `z_us_root.php` contains only directories with PHP files
that call `securePage()`:

```php
$path = [
    '', 'users/', 'usersc/', 'app/', 'app/cars/', 'app/contact/', 'app/reports/',
    'app/api/contact/', 'app/admin/', 'app/admin/includes/',
    'app/admin/includes/system/', 'app/admin/scripts/fix/',
    'app/admin/scripts/maintenance/', 'app/admin/verify/',
    'docs/', 'docs/guides/', 'docs/reference/', 'docs/stories/',
    'docs/stories/brian_walton/', 'docs/stories/SGO_2F/',
];
```

**Only add a directory to `$path` when it contains files that call
`securePage()`.** Pure API endpoints and partials do not — for example
`app/api/cars/` and `app/api/shared/` are intentionally omitted because those
endpoints authenticate inline. `app/api/contact/` is the exception: both
contact endpoints call `securePage()` so the directory is registered.
Legacy directories `app/reports/api/` and `app/cars/actions/` were removed
in v2.25.3 (endpoints consolidated under `app/api/`).

This enables:

- Proper file security checks
- Path-based security policies
- File monitoring and logging

## Template System

### How Templates Work

UserSpice uses a template layer that wraps your page content:

```text
User Request
    ↓
/app/cars/details.php (your page)
    ↓
[includes init.php]
    ↓
[includes template/prep.php]
    ↓
[securePage check]
    ↓
[Your page logic and content]
    ↓
[includes template/page_footer.php]
    ↓
Template System Renders:
    ├── Header (logo, meta tags)
    ├── Navigation Menu
    ├── Your Page Content
    └── Footer (scripts, API client)
    ↓
Response sent to browser
```

### Elan Registry Template Location

**Path**: `/usersc/templates/customizer/` with the `elanregistry` child theme

**Components**:

- `header.php` - Bootstrap 5.3.3 (cdnjs, SRI-hashed), Font Awesome, DataTables CSS, jQuery, Customizer CSS
- `navigation.php` - Navigation (extend via `file_nav_custom.php`, not directly)
- `footer.php` - Page footer and API client script
- `container_open.php` - Container div opening
- `container_close.php` - Container div closing
- `file_nav_custom.php` - Custom site navigation (survives Spice Shaker upgrades)
- `/assets/` - Template-specific CSS, child themes, and JavaScript

### Navigation: `file_nav_custom.php` vs `file_nav.php`

For file-based navigation (`$settings->navigation_type == 0`), the Customizer template
checks for `file_nav_custom.php` **before** `file_nav.php`. Always put site-specific nav
in `file_nav_custom.php` — Spice Shaker template upgrades overwrite `file_nav.php` but
leave `file_nav_custom.php` intact.

### Customizer CSS Loading Mechanism

The Customizer template uses a versioned/timestamped CSS system:

1. `header.php` loads `assets/css/revision.php` which defines:
   - `$css_revision` — current base theme filename (e.g., `custom-bootstrap-20260427100615.css`)
   - `$child_themes` — map of child theme names to timestamped CSS files

2. If `$child_theme` is set and matches a key in `$child_themes[]`, the file from
   `assets/child_themes/` is loaded (child theme path).

3. If no child theme loaded, falls back to `assets/css/$css_revision` (base theme).

4. If `usersc/templates/customizer.css` exists at template root, it loads last as override.

**Setting `$child_theme`** — must be set **before** `prep.php` is included:

- **App pages** — use `usersc/includes/elanregistry_prep.php` instead of `prep.php` directly:

  ```php
  // Sets $child_theme = 'elanregistry' then includes prep.php
  require_once $abs_us_root . $us_url_root . 'usersc/includes/elanregistry_prep.php';
  ```

- **Admin dashboard** — `usersc/includes/dashboard_overrides.php` sets
  `$child_theme = 'dashboard'` (and `$template_override = 'customizer'`).

### Customizing Templates

To customize the template without losing changes on upgrades:

1. Put site nav in `usersc/templates/customizer/file_nav_custom.php`
2. Use the `elanregistry` child theme in `assets/child_themes/` for CSS customizations
3. Never edit `file_nav.php` or the base theme CSS directly — they can be overwritten by Spice Shaker

## Server Globals (v2.15.0+)

### Why Not Use $_SERVER Directly?

```php
// WRONG - Direct $_SERVER access
$host = $_SERVER['HTTP_HOST'];           // Can be spoofed
$uri  = $_SERVER['REQUEST_URI'];         // Can be malformed
$ip   = $_SERVER['REMOTE_ADDR'];         // May be proxy IP
$ssl  = $_SERVER['HTTPS'] === 'on';      // Inconsistent format
```

### Correct Approach - Use Validated Globals

**File**: `/usersc/includes/server_globals.php`

```php
// CORRECT - Use validated globals initialized by UserSpice Server class
if ($is_https) {
    // Request is secure
}

$url = $current_origin . '/app/cars/details.php?id=' . $carId;

logger($userId, LogCategories::LOG_CATEGORY_LOGIN, "Login from $remote_addr");
```

### Available Server Globals

| Variable | Type | Source | Description |
| ---------- | ------ | -------- | ------------- |
| `$scheme` | string | `$_SERVER['REQUEST_SCHEME']` | 'http' or 'https' |
| `$is_https` | bool | `$_SERVER['HTTPS']` | Quick secure check |
| `$host` | string | `$_SERVER['HTTP_HOST']` | Hostname (no port) |
| `$method` | string | `$_SERVER['REQUEST_METHOD']` | GET, POST, PUT, DELETE |
| `$request_uri` | string | `$_SERVER['REQUEST_URI']` | Path + query |
| `$current_url` | string | Computed | Full URL with scheme and host |
| `$current_origin` | string | Computed | Scheme + host only |
| `$php_self` | string | `$_SERVER['SCRIPT_NAME']` | Script path |
| `$referer` | string | `$_SERVER['HTTP_REFERER']` | Referer (user-controlled) |
| `$user_agent` | string | `$_SERVER['HTTP_USER_AGENT']` | User agent (max 512 chars) |
| `$remote_addr` | string | `$_SERVER['REMOTE_ADDR']` | Client IP |

### Usage Examples

```php
// Build redirect URL
if ($is_https) {
    $redirect = 'https://' . $host . '/app/cars/details.php?id=' . $carId;
}
// Better: Use validated globals
$redirect = $current_origin . '/app/cars/details.php?id=' . $carId;

// Check request method
if ($method === 'POST') {
    // Process form
}

// Log user action with IP
logger($userId, LogCategories::LOG_CATEGORY_ACTION,
    "User $username logged in from $remote_addr");

// Check if secure context
if (!$is_https) {
    // Warn user about insecure connection
}
```

### What NOT to Do ⚠️

```php
// ❌ WRONG - Don't construct URLs manually from $_SERVER
$url = $_SERVER['REQUEST_SCHEME'] . '://' . $_SERVER['HTTP_HOST'];

// ❌ WRONG - Don't use $_SERVER directly for security checks
if ($_SERVER['HTTPS'] === 'on') { }

// ❌ WRONG - Don't assume $_SERVER values are safe
$userAgent = $_SERVER['HTTP_USER_AGENT'];

// ❌ CORRECT
$url = $current_origin;
if ($is_https) { }
$userAgent = $user_agent;  // Already validated and limited
```

## Complete Page Example

Here's a complete working page showing all the patterns:

**File**: `/app/cars/details.php`

```php
<?php
declare(strict_types=1);

// 1. INITIALIZATION
require_once '../../users/init.php';

// 2. TEMPLATE SETUP
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// 3. SECURITY CHECK
if (!securePage($php_self)) {
    die();
}

// 4. PAGE LOGIC
try {
    // Get car ID from query string
    $carId = (int) Input::get('id');

    if ($carId < 1) {
        throw new CarNotFoundException('Invalid car ID');
    }

    // Load car
    $car = new Car($carId);
    $carData = $car->data();

    // Get owner information
    $owner = (new Owner($carData->user_id))->data();

    // Check if user can view this car (public or owner)
    $canEdit = (int)$user->data()->id === (int)$carData->owner_id
               |  |

    // Log view
    logger((int)$user->data()->id, LogCategories::LOG_CATEGORY_CAR_VIEW,
        "Viewed car {$carData->chassis}");

} catch (CarNotFoundException $e) {
    ApiResponse::notFound('Car not found')
        ->withLogging((int)$user->data()->id, LogCategories::LOG_CATEGORY_ERROR,
            'Car not found: ' . $e->getMessage())
        ->send();
}

?>

<!-- 5. PAGE CONTENT -->
<div class="container-fluid">
    <div class="row">
        <div class="col-md-8">
            <h1><?=$carData->model_name?></h1>
            <p>Chassis: <code><?=$carData->chassis?></code></p>

            <?php if ($canEdit): ?>
                <a href="edit.php?id=<?=$carData->id?>" class="btn btn-primary">
                    Edit Car
                </a>
            <?php endif; ?>
        </div>
    </div>
</div>

<?php
// 6. TEMPLATE FOOTER - Important for API client injection
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

## Request Flow Diagram

```text
User Request for /app/cars/details.php?id=123
    ↓
PHP Processes /app/cars/details.php
    ├─→ require users/init.php
    │   ├─→ Session setup
    │   ├─→ Load z_us_root.php (path resolution)
    │   ├─→ Load class autoloaders
    │   ├─→ Load environment variables
    │   ├─→ Connect to database
    │   ├─→ Create $user object
    │   ├─→ Load $settings
    │   └─→ Initialize security (loader.php)
    │
    ├─→ require template/prep.php
    │   ├─→ Initialize template system
    │   └─→ Load navigation menu
    │
    ├─→ if (!securePage($php_self)) die()
    │   ├─→ Check user is logged in
    │   ├─→ Check page is registered
    │   └─→ Check user has permission
    │
    ├─→ Page Logic (your code)
    │   ├─→ Load car from database
    │   ├─→ Load owner information
    │   ├─→ Check permissions
    │   └─→ Log action
    │
    ├─→ Output page HTML
    │
    └─→ require template/page_footer.php
        ├─→ Close container
        ├─→ Output footer HTML
        └─→ Inject API client script
    ↓
Template System Wraps Page:
    [Header with logo]
    [Navigation menu (permission-filtered)]
    [Your page content]
    [Footer with scripts]
    ↓
Response sent to browser
```

## Troubleshooting Page Load Issues

### Problem: "Page not registered" Error

**Cause**: `securePage()` can't find the page in UserSpice database

**Solution**:

1. Go to UserSpice Admin → Page Management
2. Create/register the page with exact path
3. Verify path matches your file location exactly
4. Check that `$php_self` value is correct

**Debug**:

```php
// Add before securePage call
echo "Looking for page: $php_self";
die();
```

### Problem: "Permission denied" Even Though You Should Have Access

**Cause**: User doesn't have required permission level

**Solution**:

1. Check user's permission level in UserSpice Admin → Users
2. Check page's required permission in Page Management
3. If page requires specific permission, check `hasPerm()` calls

**Debug**:

```php
// Check current user's permissions
if ($user->isLoggedIn()) {
    $userPerms = $user->data()->permissions;
    echo "User permissions: " . json_encode($userPerms);
}
```

### Problem: Can't Find Init.php or Other Files

**Cause**: Path issue in require statement

**Solution**:

1. Use relative path from your page location
2. Or use absolute path with `$abs_us_root` and `$us_url_root`

**Correct Ways**:

```php
// Method 1: Relative path (if in /app/cars/details.php)
require_once '../../users/init.php';

// Method 2: Absolute path (works from anywhere)
require_once $abs_us_root . $us_url_root . 'users/init.php';
```

---

**Last Updated**: 2026-07-08 (v2.26.0 — Owner class rename)
**Applies to Versions**: v2.26.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Registry Installation](Registry-Installation) | **Home**: [Home](Home) | **Next**: [Page Security and Access Control](Page-Security-and-Access-Control)
