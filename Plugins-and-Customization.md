# Plugins and Customization Patterns

This page explains how to safely customize UserSpice and extend the Elan Registry application using the plugin system and customization patterns.

## The /usersc/ Philosophy: Safe Customization

### Why /usersc/ Exists

UserSpice has two directories:

| Directory | Purpose | Edit? |
|-----------|---------|-------|
| `/users/` | Core UserSpice framework | ❌ **Never** |
| `/usersc/` | Customizations & custom app | ✅ **Always** |

### Key Principle

**Everything you customize goes in `/usersc/`**—it survives UserSpice updates.

### How Updates Work

When UserSpice is updated:
1. `/users/` directory is **completely replaced**
2. `/usersc/` directory is **never touched**
3. Your customizations remain safe

### Structure

```
/usersc/
├── /classes/           ← Custom classes
├── /includes/          ← Custom helpers and overrides
├── /plugins/           ← Plugin system
├── /templates/         ← Site templates
├── /widgets/           ← Dashboard widgets
└── /cache/             ← Runtime cache
```

## Plugin System Overview

### What is a Plugin?

A plugin extends UserSpice functionality by:
- Adding new functions
- Overriding default behavior
- Hooking into page initialization
- Adding settings to admin panel

### Plugin Structure

Each plugin is a directory with:

```
/usersc/plugins/pluginname/
├── info.xml           ← Plugin metadata
├── override.php       ← Override UserSpice defaults
├── functions.php      ← Custom functions
├── footer.php         ← Footer injection (javascript, etc)
└── icon.jpg           ← Admin panel icon
```

### info.xml - Plugin Metadata

**Location**: `plugins/pluginname/info.xml`

**Purpose**: Describe plugin to UserSpice

**Example**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<plugin>
  <name>Recaptcha</name>
  <author>UserSpice Team</author>
  <website>https://userspice.com</website>
  <version>1.0</version>
  <description>Add Google reCaptcha to login and registration forms</description>
  <permissions>
    <permission name="manage_recaptcha">Manage reCaptcha Settings</permission>
  </permissions>
  <settings>
    <setting name="recaptcha_site_key">Site Key</setting>
    <setting name="recaptcha_secret_key">Secret Key</setting>
  </settings>
</plugin>
```

### Enabling Plugins

**File**: `/usersc/plugins.ini.php`

**Example**:
```php
<?php
// List of enabled plugins
return [
    'recaptcha' => true,
    'sendinblue' => true,
    'hooker' => true,
];
?>
```

**To Enable**: Set plugin value to `true`
**To Disable**: Set plugin value to `false`

### Plugin Loading Sequence

1. UserSpice loads `plugins.ini.php`
2. For each enabled plugin:
   - Load `info.xml`
   - Include `functions.php` (if exists)
   - Include `override.php` (if exists)
   - Include `footer.php` during page footer (if exists)
3. Custom functions available throughout application

## Elan Registry Plugins

### Installed Plugins

| Plugin | Purpose |
|--------|---------|
| `autoassignun` | Auto-assign usernames from email |
| `getsettings` | Load app settings from database |
| `hooker` | Hook system for extensibility |
| `recaptcha` | Google reCaptcha for forms |
| `sendinblue` | Email service integration |

### Example: Recaptcha Plugin Configuration

**File**: `/usersc/plugins/recaptcha/info.xml`

```xml
<plugin>
  <name>Recaptcha</name>
  <settings>
    <setting name="recaptcha_site_key">Your Site Key</setting>
    <setting name="recaptcha_secret_key">Your Secret Key</setting>
  </settings>
</plugin>
```

**Usage in Forms**:
```php
<form method="POST">
    <?=Token::generate('login')?>

    <!-- reCaptcha rendered by plugin -->
    <div class="g-recaptcha" data-sitekey="<?=$settings['recaptcha_site_key']?>"></div>

    <button type="submit">Login</button>
</form>
```

## Custom Functions Pattern

### Location and Purpose

**File**: `/usersc/includes/custom_functions.php`

**Purpose**: Define helper functions used throughout the application

### Core Custom Functions in Elan Registry

```php
// Get user with profile data (most important!)
function getUserWithProfile(int $user_id): ?object { ... }

// Check if user is registry admin
function isRegistryAdmin(?int $userId = null): bool { ... }

// Get base URL from settings
function getBaseUrl(): string { ... }

// Get admin email(s)
function getAdminEmails(): string { ... }

// Safe integer extraction from database
function dbInt(mixed $value, string $property = 'id'): int { ... }

// Safe integer with null fallback
function dbIntOrNull(mixed $value, string $property = 'id'): ?int { ... }

// Get current user ID (type-safe)
function currentUserId(): int { ... }
```

### Adding New Custom Functions

**Location**: `/usersc/includes/custom_functions.php`

**Pattern**:
```php
<?php
// Add your function at end of file
// Functions are automatically available after init.php

/**
 * Check if car is owned by current user
 *
 * @param int $carId Car ID
 * @return bool True if current user owns car
 */
function isCarOwnedByCurrentUser(int $carId): bool {
    global $db, $user;

    if (!$user->isLoggedIn()) {
        return false;
    }

    $result = $db->query(
        "SELECT owner_id FROM cars WHERE id = ?",
        [$carId]
    )->first();

    return $result && (int)$result->owner_id === (int)$user->data()->id;
}

/**
 * Get all cars for current user
 *
 * @return array Array of car objects
 */
function getCurrentUserCars(): array {
    global $db, $user;

    if (!$user->isLoggedIn()) {
        return [];
    }

    return $db->query(
        "SELECT * FROM cars WHERE owner_id = ? ORDER BY created_at DESC",
        [(int)$user->data()->id]
    )->results();
}
?>
```

### Usage

```php
<?php
require_once '../../users/init.php';

// Your custom functions are now available
$myCars = getCurrentUserCars();
if (isCarOwnedByCurrentUser($carId)) {
    // User owns this car
}
?>
```

## Custom Loader Pattern

### Purpose

Site-wide initialization that runs on **every page request**.

### Location

**File**: `/usersc/includes/loader.php`

**Purpose**: Custom initialization hooks before template renders

### Example: Custom Loader

```php
<?php
// /usersc/includes/loader.php

// This runs on every page request

// Example 1: Set up custom globals
if (isset($user)) {
    // User is loaded, do something
    define('CURRENT_USER_ID', (int)$user->data()->id);
}

// Example 2: Initialize services
// (don't echo - no output allowed here!)

// Example 3: Check conditions
// (common checks that apply to all pages)
?>
```

### ⚠️ CRITICAL: No Echo in Loader!

**WRONG ❌**:
```php
<?php
echo "Loader running";  // ❌ BREAKS PAGES!
?>
```

**CORRECT ✅**:
```php
<?php
// Silent execution only - no output
define('MY_CONSTANT', 'value');
$_SESSION['check'] = true;
?>
```

## Custom Classes

### Location

**Directory**: `/usersc/classes/`

**Purpose**: Define business logic classes

### Structure

```
/usersc/classes/
├── Car.php                    ← Car facade
├── ElanRegistryOwner.php      ← Owner wrapper
├── ApiResponse.php            ← API response factory
├── AppConstants.php           ← App constants
├── CarErrorMessages.php       ← Error messages
├── LogCategories.php          ← Log category constants
├── /Car/                      ← Car services
│   ├── CarValidator.php
│   ├── CarImageProcessor.php
│   ├── CarRepository.php
│   └── ...
├── /Exceptions/               ← Exception classes
│   ├── ElanRegistryException.php
│   ├── CarException.php
│   ├── CarValidationException.php
│   └── ...
└── class.autoloader.php       ← Auto-loader
```

### Auto-Loading

**File**: `/usersc/classes/class.autoloader.php`

Classes are **automatically loaded** after init.php:

```php
<?php
require_once '../../users/init.php';

// All classes are auto-loaded, no need to require:
$car = new Car($carId);
$owner = new ElanRegistryOwner($userId);
$response = ApiResponse::success('Done');
?>
```

## Template Customization

### Location

**Directory**: `/usersc/templates/ElanRegistry/`

### Template Files

```
/usersc/templates/ElanRegistry/
├── header.php              ← Page header
├── footer.php              ← Page footer
├── navigation.php          ← Navigation menu
├── container_open.php      ← Container opening
├── container_close.php     ← Container closing
├── /assets/
│   ├── /css/
│   │   └── style.css
│   └── /js/
│       └── script.js
└── preview.php             ← Template preview
```

### Customizing Header

**Default Location**: `/users/templates/header.php`

**Custom Location**: `/usersc/templates/ElanRegistry/header.php`

**What It Contains**:
- Meta tags
- CSS links
- Page title
- Logo/branding

**Example Custom Header**:
```php
<?php
// /usersc/templates/ElanRegistry/header.php
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?=$page_title ?? 'Elan Registry'?></title>

    <!-- Custom branding -->
    <link rel="icon" href="/app/images/favicon.ico">

    <!-- Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- Custom styles -->
    <link href="<?=$us_url_root?>usersc/templates/ElanRegistry/assets/css/style.css" rel="stylesheet">
</head>
<body>
    <div id="page-wrapper">
```

### Customizing Navigation

**File**: `/usersc/templates/ElanRegistry/navigation.php`

See [Navigation and Menus](Navigation-and-Menus) page for details.

### Customizing Footer

**File**: `/usersc/templates/ElanRegistry/footer.php`

```php
<?php
// /usersc/templates/ElanRegistry/footer.php
?>
<footer class="mt-5 py-4 border-top">
    <div class="container">
        <p>&copy; 2026 Elan Registry. All rights reserved.</p>
    </div>
</footer>

<!-- API Client (important for AJAX!) -->
<script src="<?=$us_url_root?>app/assets/js/api-client.js"></script>
</body>
</html>
```

## Common Customization Patterns

### Pattern 1: Add a New Secure Page

**Step 1**: Create page file
```php
<?php
// /app/mypage/index.php

declare(strict_types=1);

require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

if (!securePage($php_self)) {
    die();
}

// Your page logic here
?>

<div class="container">
    <h1>My Page</h1>
</div>

<?php
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

**Step 2**: Register in UserSpice Admin
- Go to Admin → Page Management
- Add page with path: `/app/mypage/index.php`
- Set required permission level

**Step 3**: Update z_us_root.php (if new directory)
```php
$path = [
    // ... existing paths ...
    'app/mypage/',  ← Add this if new directory
];
```

### Pattern 2: Add Custom Helper Function

**File**: `/usersc/includes/custom_functions.php`

```php
<?php
/**
 * Get cars verified by current admin
 * @return array
 */
function getVerifiedByCurrentAdmin(): array {
    global $db, $user;

    return $db->query(
        "SELECT * FROM cars WHERE verified_by = ?",
        [(int)$user->data()->id]
    )->results();
}
?>
```

**Usage**:
```php
<?php
$cars = getVerifiedByCurrentAdmin();
?>
```

### Pattern 3: Add Custom Class

**File**: `/usersc/classes/CarStatistics.php`

```php
<?php
declare(strict_types=1);

namespace ElanRegistry;

class CarStatistics {
    private $db;

    public function __construct() {
        $this->db = \DB::getInstance();
    }

    /**
     * Get total cars in registry
     */
    public function getTotalCars(): int {
        $result = $this->db->query(
            "SELECT COUNT(*) as count FROM cars"
        )->first();
        return (int)$result->count;
    }

    /**
     * Get cars by model
     */
    public function getCarsByModel(string $model): array {
        return $this->db->query(
            "SELECT * FROM cars WHERE model_name = ?",
            [$model]
        )->results();
    }
}
?>
```

**Usage**:
```php
<?php
require_once '../../users/init.php';

$stats = new CarStatistics();
echo "Total cars: " . $stats->getTotalCars();
?>
```

### Pattern 4: Override Default Behavior

**File**: `/usersc/plugins/myplugin/override.php`

```php
<?php
// Override UserSpice default behavior

// Example: Change session timeout
ini_set('session.gc_maxlifetime', 7200);  // 2 hours

// Example: Custom email settings
// (would be set in admin panel typically)
?>
```

## Update Procedures

### When UserSpice Updates

1. **Before Update**: Backup `/usersc/` directory
2. **Update `/users/`**: UserSpice updates this directory
3. **Test thoroughly**: Check all customizations still work
4. **Check for breaking changes**: Review UserSpice release notes

### Handling Breaking Changes

If UserSpice update breaks your customization:

1. **Identify issue**: Which feature broke?
2. **Check release notes**: Was API changed?
3. **Update custom code**: Adapt to new API
4. **Test**: Verify fix works
5. **Document**: Note what changed

## Migration Patterns

### Migrating from Global Variables to Custom Functions

**Before** (❌ Old Pattern):
```php
// Direct global access scattered throughout code
global $user, $db, $settings;
$userId = (int)$user->data()->id;
```

**After** (✅ New Pattern):
```php
// Use helper function
$userId = currentUserId();
```

### Migrating from Scattered Functions to Services

**Before** (❌ Old Pattern):
```php
// Random helper functions everywhere
function getCars() { ... }
function getCarById() { ... }
function createCar() { ... }
```

**After** (✅ New Pattern):
```php
// Organized service class
class CarService {
    public function getCars() { ... }
    public function getCarById() { ... }
    public function createCar() { ... }
}
```

## Best Practices

✅ **DO**:
- Keep customizations in `/usersc/` (never `/users/`)
- Use custom functions for repeated logic
- Create service classes for complex operations
- Document your customizations
- Use typed exceptions for error handling
- Test after UserSpice updates
- Keep security in mind (validate all input)

❌ **DON'T**:
- Edit `/users/` directory (it gets replaced on updates)
- Modify UserSpice core files
- Add business logic to page files (use classes/functions)
- Forget to register pages in UserSpice admin
- Skip CSRF tokens in forms
- Use direct database access without prepared statements
- Echo output in loader.php

## Troubleshooting Customizations

### Custom Function Not Found

**Cause**: Not loaded after init.php

**Solution**:
```php
<?php
require_once '../../users/init.php';  // Must come first

// Now custom functions are available
getMyCustomFunction();
?>
```

### Class Not Auto-Loading

**Cause**: Not in `/usersc/classes/` directory

**Solution**: Put class in `/usersc/classes/` and UserSpice auto-loads it

**Check**:
```php
// If this line doesn't work, class isn't in right location
$object = new MyCustomClass();
```

### Plugin Not Enabling

**Cause**: Not listed in `/usersc/plugins.ini.php`

**Solution**:
```php
<?php
return [
    'my_plugin' => true,  ← Add this line
];
?>
```

### Template Changes Not Appearing

**Cause**: File in wrong location

**Solution**: Put template override in `/usersc/templates/ElanRegistry/`

**Check Path**:
- ❌ Wrong: `/users/templates/ElanRegistry/header.php`
- ✅ Correct: `/usersc/templates/ElanRegistry/header.php`

## Real-World Examples

### Example 1: Add Custom Welcome Message

**File**: `/usersc/includes/custom_functions.php`

```php
<?php
function getWelcomeMessage(): string {
    global $user;

    if (!$user->isLoggedIn()) {
        return "Welcome to Elan Registry";
    }

    $fname = $user->data()->fname ?? 'Friend';
    return "Welcome back, {$fname}!";
}
?>
```

**Usage**:
```php
<?php
require_once '../../users/init.php';
?>
<h1><?=getWelcomeMessage()?></h1>
```

### Example 2: Add Statistics Service

**File**: `/usersc/classes/RegistryStatistics.php`

```php
<?php
declare(strict_types=1);

class RegistryStatistics {
    private $db;

    public function __construct() {
        $this->db = \DB::getInstance();
    }

    public function getTotalCars(): int {
        $result = $this->db->query("SELECT COUNT(*) as cnt FROM cars")->first();
        return (int)($result->cnt ?? 0);
    }

    public function getTotalOwners(): int {
        $result = $this->db->query("SELECT COUNT(DISTINCT owner_id) as cnt FROM cars")->first();
        return (int)($result->cnt ?? 0);
    }

    public function getOwnerCarCount(int $ownerId): int {
        $result = $this->db->query(
            "SELECT COUNT(*) as cnt FROM cars WHERE owner_id = ?",
            [$ownerId]
        )->first();
        return (int)($result->cnt ?? 0);
    }
}
?>
```

**Usage**:
```php
<?php
$stats = new RegistryStatistics();
echo "Total cars: " . $stats->getTotalCars();
echo "Total owners: " . $stats->getTotalOwners();
echo "Owner's cars: " . $stats->getOwnerCarCount($userId);
?>
```

---

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.13.0 - v2.14.x
**UserSpice Version**: 6.0.3

**Previous**: [Navigation and Menus](Navigation-and-Menus)
