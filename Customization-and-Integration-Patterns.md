# Customization and Integration Patterns

This page explains how to safely customize and extend Elan Registry using established patterns.

## The Philosophy: Safe Customization

Elan Registry is built to be customizable without breaking when UserSpice updates. The key is understanding where to put code:

```text
/users/              ← UserSpice core (NEVER customize here)
/usersc/             ← Safe customization zone (ALWAYS customize here)
```

UserSpice is designed so it knows not to overwrite anything in `/usersc/`, no matter what version updates you do.

## Override and Extension Points

### 1. Custom Classes

**Location**: `/usersc/classes/`

**Purpose**: Domain-specific business logic

**Pattern**:

```php
// /usersc/classes/Car/Car.php  (namespace ElanRegistry\Car)
use ElanRegistry\DatabaseInterface;

class Car {
    private DatabaseInterface $_db;
    private $_data;

    // The optional $db seam lets a test inject a double; production callers
    // omit it and get the shared dbi() connection.
    public function __construct(?int $id = null, ?DatabaseInterface $db = null) {
        $this->_db = $db ?? dbi();
        if ($id) {
            $this->find($id);
        }
    }

    public function find(int $id): self {
        $this->_data = $this->_db->query(
            "SELECT * FROM cars WHERE id = ?",
            [$id]
        )->first();
        return $this;
    }

    public function data(): ?object {
        return $this->_data;
    }

    public function exists(): bool {
        return $this->_data !== null;
    }

    public function create(array $fields): bool {
        // Validation, sanitization, logging
        return $this->_db->insert('cars', $fields);
    }

    public function update(array $fields): bool {
        return $this->_db->update('cars', $this->_data->id, $fields);
    }
}
```

**Key Rules**:

- Take database access as an injected `ElanRegistry\DatabaseInterface`, never
  by calling `DB::getInstance()` inside the class (v2.29.1+). Two shapes are in
  use, both correct:
  - **Required injection** for repositories and services (`CarRepository`,
    `CarTransferRepository`, `CarDataTablesService`, `StatisticsDataService`) —
    the constructor takes `DatabaseInterface` with no default.
  - **Optional injection defaulting to `dbi()`** for domain value objects
    (`Car`, `Owner`, `CarModel`) — `?DatabaseInterface $db = null`, then
    `$db ?? dbi()`.
- `dbi()` (in `usersc/includes/custom_functions.php`) returns a memoized
  `DbAdapter` wrapping UserSpice's `\DB`. The adapter is a 1:1 pass-through, so
  `query()` still does **not** throw — check `$db->error()` after every query
  and treat an empty result as "error or empty," never as "empty."
- Throw custom exceptions for errors
- Use `logger()` for audit trail
- Validate and sanitize input in the class

### 2. Custom Helper Functions

**Location**: `/usersc/includes/custom_functions.php`

**Purpose**: Reusable utility functions

**Pattern**:

> **Note:** combined user+profile data is **not** a helper function. Use the
> `Owner` class — `(new Owner($userId))->data()`. A `getUserWithProfile()`
> helper existed until v2.26.2 and was removed (#1148); do not reintroduce it.

```php
// Get the environment-aware base URL
function getBaseUrl(): string {
    return rtrim($_ENV['APP_URL'] ?? '', '/');
}

// Check if user is registry admin
function isRegistryAdmin(int $userId): bool {
    global $db;
    $user = $db->query("SELECT * FROM users WHERE id = ?", [$userId])->first();
    return $user && (int)$user->permissions === 2;
}

// Log action with user context
function logAction(int $userId, string $category, string $message): void {
    logger($userId, $category, $message);
}
```

**Best Practices**:

- Keep functions focused and single-purpose
- Document parameters and return types
- Use global variables sparingly (inject when possible)
- Reuse rather than duplicate logic

### 3. Custom Server Globals

**Location**: `/usersc/includes/server_globals.php`

**Purpose**: Validated server variables safe to use

**Pattern**:

```php
// Already validated by UserSpice
$scheme              // 'http' or 'https'
$is_https            // boolean
$host                // hostname
$method              // 'GET', 'POST', etc
$request_uri         // Full URI with query string
$current_url         // Full URL (scheme://host/path)
$current_origin      // Just scheme://host
$php_self            // Script path
$referer             // HTTP referer
$user_agent          // Sanitized user agent
$remote_addr         // Client IP
```

**Usage**:

```php
// ✅ CORRECT: Use validated globals
if ($is_https) {
    // Request is secure
}

$redirect = $current_origin . '/app/cars/details.php?id=' . $carId;

// ❌ WRONG: Don't use $_SERVER directly
if ($_SERVER['HTTPS'] === 'on') { }
$redirect = $_SERVER['REQUEST_SCHEME'] . '://' . $_SERVER['HTTP_HOST'];
```

### 4. Custom Templates

**Location**: `usersc/templates/customizer/assets/child_themes/elanregistry/`

**Purpose**: Site branding and layout customization via the Customizer child theme (Bootstrap 5.3.3)

**Key files**:

- `consolidated.css` — Registry-specific styles (edit this, not `.min.css`)
- `customizer.css` — Additional Customizer styles (project-owned, tracked by git)
- `file_nav_custom.php` — Add nav items here (do not edit `navigation.php` directly)

**What NOT to modify**:

- Any file in `usersc/templates/customizer/` not listed as project-owned above

**Extending**:

- Add nav content via `usersc/templates/customizer/file_nav_custom.php`
- Add footer content via `usersc/includes/footer.php` (JS injection)
- Run `npm run build` after editing CSS to regenerate `consolidated.min.css`

**Key Points**:

- All custom class extensions go in `usersc/classes/` under `ElanRegistry\` namespace
- Do not modify files under `users/` — extend via custom classes instead
- Use validated globals (`$current_origin`, not `$_SERVER`) for URLs in any template work

### 5. Plugin System

**Location**: `/usersc/plugins/`

**Purpose**: Add functionality without modifying core files

**Structure**:

```text
/usersc/plugins/
├── /YourPlugin/
│   ├── plugin.json
│   ├── init.php
│   └── /classes/
│       └── YourPlugin.php
```

**Example Plugin**:

```php
// /usersc/plugins/LocationGeocoder/plugin.json
{
    "name": "Location Geocoder",
    "version": "1.0.0",
    "description": "Automatically geocode addresses to coordinates",
    "hooks": ["profile_update"]
}

// /usersc/plugins/LocationGeocoder/init.php
<?php
class LocationGeocoder {
    public static function onProfileUpdate($userId, $profileData) {
        // Add location geocoding
        if (!empty($profileData['city'])) {
            $coords = self::geocodeAddress(
                $profileData['city'],
                $profileData['state'],
                $profileData['country']
            );
            // Update profile with coordinates
        }
    }
}
```

## Owner Data Management Patterns

### Getting Owner Data

Use the `Owner` class (`ElanRegistry\Owner`) for all combined user+profile
access:

```php
use ElanRegistry\Owner;

$owner = new Owner($userId);
$ownerData = $owner->data();   // ?object — user fields + profile fields

echo $ownerData->fname;        // User field
echo $ownerData->city;         // Profile field

// Check existence before use
if (!$owner->exists()) {
    // User not found
}
```

**Why one pattern?**

- `Owner` is the single entry point for user+profile reads and updates.
- Earlier versions offered a `getUserWithProfile()` helper as a "quick lookup"
  alternative. It was **removed in v2.26.2** (#1148) — `Owner::data()` returns
  the same flat object, so there is no longer a choice to make.
- `data()` returns `?object`; always null-check or call `exists()` first.
- `Owner::update()` filters input through an allowlist, so `permissions` and
  `active` cannot be written through the profile-update path.

### Updating Owner Data

### Pattern: Always update source, triggers handle sync

```php
// ❌ WRONG: Don't update denormalized fields
$db->query(
    "UPDATE cars SET owner_location = ? WHERE id = ?",
    [$newCity, $carId]
);  // Wrong! Triggers will overwrite it!

// ✅ CORRECT: Update profile, triggers sync
$db->query(
    "UPDATE profiles SET city = ? WHERE user_id = ?",
    [$newCity, $userId]
);
// Database triggers automatically update cars table
```

**How triggers work**:

```sql
-- When user profile updates
CREATE TRIGGER sync_profile_to_cars
AFTER UPDATE ON profiles
FOR EACH ROW
  UPDATE cars
  SET owner_location = CONCAT(
      IF(NEW.city, NEW.city, ''),
      IF(NEW.state, CONCAT(', ', NEW.state), ''),
      IF(NEW.country, CONCAT(', ', NEW.country), '')
  )
  WHERE owner_id = NEW.user_id;
```

### Location Coordinates

**Built-in Pattern**: Coordinates come from the frontend `LocationPicker` widget

**How it works**:

1. Owner selects location via the `LocationPicker` widget (city, state, country)
2. Widget queries OpenStreetMap Nominatim to resolve coordinates
3. Coordinates are submitted with the form and stored directly
4. No server-side geocoding API call is made during the normal flow

**LocationService** (`usersc/classes/LocationService.php`) handles server-side
location autocomplete and reverse geocoding via Nominatim — no API key required.

## Permission Patterns

### Page-Level Access Control

**Pattern**: Entire page restricted to certain users

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Page registered in UserSpice with permission level 2 only
if (!securePage($php_self)) {
    die();
}

// All code here is admin-only
$users = $db->query("SELECT * FROM users")->results();
?>
```

### Feature-Level Access Control

**Pattern**: Page accessible to all, but some features restricted

```php
<?php
if (!securePage($php_self)) {
    die();
}

$cars = $db->query("SELECT * FROM cars")->results();
?>

<h1>Car Registry</h1>
<table>
    <?php foreach ($cars as $car): ?>
        <tr>
            <td><?=$car->model_name?></td>
            <td>
                <!-- View always available -->
                <a href="details.php?id=<?=$car->id?>">View</a>

                <!-- Edit only for owner or admin -->
                <?php if (hasPerm([2, 3]) || (int)$car->owner_id === (int)$user->data()->id): ?>
                    <a href="edit.php?id=<?=$car->id?>">Edit</a>
                <?php endif; ?>
            </td>
        </tr>
    <?php endforeach; ?>
</table>
```

### Data-Level Access Control

**Pattern**: User can access page, but only data they own

```php
<?php
if (!securePage($php_self)) {
    die();
}

$carId = (int) Input::get('id');
$car = new Car($carId);

// Check ownership or admin
$isOwner = (int)$car->data()->owner_id === (int)$user->data()->id;
$isAdmin = hasPerm([2, 3]);

if (!$isOwner && !$isAdmin) {
    ApiResponse::forbidden('You cannot edit this car')->send();
}

// User has permission, show edit form
if ($method === 'POST') {
    Token::check(Input::get('csrf'));
    $car->update([...]);
}
?>

<!-- Edit form -->
```

## Integration Patterns

### Handling Errors with Exceptions

**Pattern**: Throw custom exceptions, catch with ApiResponse

```php
try {
    $carId = (int) Input::get('id');

    if ($carId < 1) {
        throw new InvalidArgumentException('Invalid car ID');
    }

    $car = new Car($carId);

    if (!$car->exists()) {
        throw new CarNotFoundException('Car not found');
    }

    // Continue with business logic

} catch (CarNotFoundException $e) {
    ApiResponse::notFound('Car not found')->send();
} catch (InvalidArgumentException $e) {
    ApiResponse::badRequest('Invalid input: ' . $e->getMessage())->send();
} catch (Exception $e) {
    ApiResponse::serverError('An error occurred')->send();
}
```

**ApiResponse Class**:

The `ApiResponse` class provides consistent JSON responses for AJAX endpoints and API calls. It automatically includes proper HTTP status codes and CSRF tokens for subsequent requests.

Available response methods:

- `ApiResponse::success(message)` - 200 OK response
- `ApiResponse::badRequest(message)` - 400 Bad Request (invalid input)
- `ApiResponse::forbidden(message)` - 403 Forbidden (permission denied)
- `ApiResponse::notFound(message)` - 404 Not Found (resource doesn't exist)
- `ApiResponse::serverError(message)` - 500 Server Error (unexpected error)

All responses include a CSRF token in the JSON for protecting subsequent requests. Use `->send()` to output and exit.

**Custom Exception Classes**:

```php
// /usersc/classes/Exceptions/CarNotFoundException.php
namespace ElanRegistry\Exceptions;

class CarNotFoundException extends \Exception {
    public function __construct($message = 'Car not found') {
        parent::__construct($message);
    }
}
```

### CSRF Protection in Forms

**Pattern**: Generate token in form, validate before processing

```php
<?php
if ($method === 'POST') {
    // Check CSRF token FIRST, before processing
    Token::check(Input::get('csrf'));

    // Then process form
    $car->update([...]);
}
?>

<!-- Generate token in form -->
<form method="POST">
    <?=Token::generate()?>

    <input type="text" name="body_color" required>
    <button type="submit">Save</button>
</form>
```

### Input Validation Pipeline

**Pattern**: Validate → Sanitize → Type Cast → Use

```php
try {
    // Get and type cast integer
    $carId = (int) Input::get('id');

    // Validate range
    if ($carId < 1) {
        throw new InvalidArgumentException('ID must be positive');
    }

    // Sanitize text input
    $color = Input::raw('body_color');

    if (empty($color)) {
        throw new InvalidArgumentException('Color is required');
    }

    // Now safe to use
    $car->update(['body_color' => $color]);

} catch (InvalidArgumentException $e) {
    ApiResponse::badRequest($e->getMessage())->send();
}
```

### Database Query Pattern

**Pattern**: Prepared statements with parameterized values

```php
// ❌ WRONG: SQL injection risk
$carId = Input::get('id');
$result = $db->query("SELECT * FROM cars WHERE id = $carId");

// ✅ CORRECT: Prepared statement
$carId = (int) Input::get('id');
$result = $db->query(
    "SELECT * FROM cars WHERE id = ?",
    [$carId]
);

// ✅ ALSO CORRECT: Named parameters
$result = $db->query(
    "SELECT * FROM cars WHERE owner_id = :owner_id AND status = :status",
    [':owner_id' => $userId, ':status' => 'active']
);
```

### Logging Pattern

**Pattern**: Log significant actions with context

```php
try {
    $car->update(['body_color' => Input::raw('body_color')]);

    // Log success with details
    logger(
        (int)$user->data()->id,
        LogCategories::LOG_CATEGORY_CAR_EDIT,
        "Updated car {$car->data()->chassis}: color changed"
    );

    ApiResponse::success('Car updated')->send();

} catch (Exception $e) {
    // Log error with exception details
    logger(
        (int)$user->data()->id,
        LogCategories::LOG_CATEGORY_ERROR,
        "Car update failed: " . $e->getMessage()
    );

    ApiResponse::serverError('Update failed')->send();
}
```

## Best Practices Summary

### DO

✅ Put custom code in `/usersc/`
✅ Use domain classes for business logic
✅ Use helper functions for repeated operations
✅ Use validated globals for server variables
✅ Use prepared statements for database queries
✅ Throw custom exceptions for errors
✅ Log significant actions
✅ Validate all user input
✅ Check permissions before showing data
✅ Update source data, let triggers sync

### DON'T

❌ Put custom code in `/users/` (it will be overwritten)
❌ Manually query tables from page code (use classes)
❌ Concatenate values into SQL (use prepared statements)
❌ Access `$_SERVER` directly (use validated globals)
❌ Update denormalized fields directly (use triggers)
❌ Skip CSRF checks for "just this form"
❌ Assume input is safe (always validate/sanitize)
❌ Show data without permission checks
❌ Forget to log important actions
❌ Build custom JOINs for owner data (use the `Owner` class)

## Migration Example: Old Pattern to New Pattern

### Before (❌ Old Pattern)

```php
<?php
// Old code without proper patterns
require_once '../../users/init.php';

$carId = $_GET['id'];  // No type casting!
$result = $db->query(
    "SELECT u.*, p.*, c.* FROM users u
     LEFT JOIN profiles p ON u.id = p.user_id
     JOIN cars c ON u.id = c.owner_id
     WHERE c.id = $carId"  // SQL injection risk!
);

$car = $result->first();

// No validation, no logging, no error handling
$_POST['color'] = $_POST['color'];  // Unvalidated!
$db->query(
    "UPDATE cars SET body_color = '" . $_POST['color'] . "' WHERE id = $carId"
);

echo "Updated!";  // Unescaped output!
?>
```

### After (✅ New Pattern)

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

if (!securePage($php_self)) {
    die();
}

try {
    // Type casting and validation
    $carId = (int) Input::get('id');
    if ($carId < 1) {
        throw new InvalidArgumentException('Invalid car ID');
    }

    // Use domain class
    $car = new Car($carId);
    if (!$car->exists()) {
        throw new CarNotFoundException('Car not found');
    }

    // Check ownership
    $isOwner = (int)$car->data()->owner_id === (int)$user->data()->id;
    if (!$isOwner && !hasPerm([2])) {
        ApiResponse::forbidden('Not authorized')->send();
    }

    // Process form with CSRF check
    if ($method === 'POST') {
        Token::check(Input::get('csrf'));

        $color = Input::raw('body_color');
        if (empty($color)) {
            throw new InvalidArgumentException('Color required');
        }

        $car->update(['body_color' => $color]);

        logger(
            (int)$user->data()->id,
            LogCategories::LOG_CATEGORY_CAR_EDIT,
            "Updated car color"
        );

        ApiResponse::success('Car updated')->send();
    }

} catch (CarNotFoundException $e) {
    ApiResponse::notFound('Car not found')->send();
} catch (InvalidArgumentException $e) {
    ApiResponse::badRequest($e->getMessage())->send();
} catch (Exception $e) {
    ApiResponse::serverError('Update failed')->send();
}
?>
```

## Key Takeaways

1. **Safe Customization Zone**: Everything in `/usersc/` is yours—it survives updates
2. **Don't Edit Core**: Never modify `/users/` or core UserSpice files
3. **Use Established Patterns**: Follow existing class and helper function patterns
4. **Security Throughout**: Validate input, check permissions, use prepared statements
5. **Domain Classes**: Business logic lives in `/usersc/classes/`
6. **Helper Functions**: Reusable operations in `/usersc/includes/custom_functions.php`
7. **Logging**: Log all significant actions for audit trail
8. **Error Handling**: Use custom exceptions and ApiResponse consistently
9. **Owner Data**: Update source (users/profiles), triggers handle sync
10. **Plugin System**: Use plugins for optional features

## Plugin System

### What is a Plugin?

A plugin extends UserSpice functionality by:

- Adding new functions
- Overriding default behavior
- Hooking into page initialization
- Adding settings to admin panel

### Plugin Structure

Each plugin is a directory with:

```text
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
  <name>Hooker</name>
  <author>UserSpice Team</author>
  <website>https://userspice.com</website>
  <version>1.0</version>
  <description>Custom hook injection system for adding code at defined page positions</description>
  <permissions>
    <permission name="manage_hooks">Manage Hooks</permission>
  </permissions>
</plugin>
```

### Enabling Plugins

**File**: `/usersc/plugins.ini.php`

**Example**:

```php
<?php
// List of enabled plugins
return [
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

### Elan Registry Installed Plugins

| Plugin | Purpose |
| -------- | --------- |
| `autoassignun` | Auto-assign usernames from email |
| `getsettings` | Load app settings from database |
| `hooker` | Hook system for extensibility; used by Turnstile bot protection hooks |
| `sendinblue` | Email service integration (optional) |

> **Note**: The `reCAPTCHA` plugin was removed in v2.18.0. Bot protection is now
> provided by Cloudflare Turnstile, implemented as Hooker hooks in
> `usersc/plugins/hooker/hooks/`. No separate plugin is required.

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

### ⚠️ CRITICAL: No Echo in Loader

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

## Advanced Owner Management Patterns

### Location Coordinate System

**How coordinates are set:**

- Coordinates come from the `LocationPicker` frontend widget via OpenStreetMap Nominatim
- The widget submits `lat` and `lon` alongside city/state/country in the form POST
- `ElanRegistryOwner::update()` stores the submitted coordinates directly — no server-side geocoding

```php
// ✅ Location updates — coordinates supplied by frontend LocationPicker
use ElanRegistry\Owner;
$owner = new Owner($userId);
$owner->update([
    'id'      => $userId,
    'city'    => 'Portland',
    'state'   => 'Oregon',
    'country' => 'United States',
    'lat'     => 45.5152,   // from LocationPicker widget
    'lon'     => -122.6784, // from LocationPicker widget
    'csrf'    => Token::generate()
]);
```

**Location services:**

- `LocationService` (`usersc/classes/LocationService.php`) — Nominatim-backed autocomplete and reverse geocoding; no API key required
- Coordinates rounded to 4 decimal places (~11 meter accuracy)
- Failed location lookups are logged for troubleshooting

### Admin Interface Structure

**Consolidated Management Interface:**

- **Location**: `app/admin/index.php` (renamed from `manage-consolidated.php` in v2.25.3)
- **Purpose**: Unified admin interface for all registry management tasks
- **Tabs Available**:
  - **Car/Owner Relationships**: Transfer requests and ownership management
  - **Manage Cars**: Car data quality issues and duplicate detection
  - **Owner Management**: Owner profiles with search and quality reports
  - **System Maintenance**: Database cleanup and maintenance tasks
  - **Settings**: Configuration management
  - **Account Cleanup**: User account management

**Quality Badge System:**

- Dynamic badges show issue counts on relevant tabs
- Owner Management tab shows owner-specific quality issues
- Manage Cars tab shows car-specific quality issues
- Badges update in real-time based on database state

**Owner Management Features:**

- Advanced search with UNION-based prioritization (exact matches first)
- Real-time geocoding feedback with visual indicators
- Profile quality scoring and completion tracking
- Bulk location synchronization to owned cars

### Owner Profile Access

```php
// ✅ PREFERRED: Use existing custom function for complete owner data
$owner = (new Owner($userId))->data();
if ($owner) {
    echo "Owner: {$owner->fname} {$owner->lname}";
    echo "Location: {$owner->city}, {$owner->state}, {$owner->country}";
    echo "Coordinates: {$owner->lat}, {$owner->lon}";
}

// ✅ ACCEPTABLE: When you need update or business logic methods
use ElanRegistry\Owner;
$owner = new Owner($userId);
if ($owner->exists()) {
    $owner->update(['city' => 'Portland', 'state' => 'Oregon', 'country' => 'USA', ...]);
    $owner->syncLocationToCars();
}
```

### Location Updates

```php
// ✅ CORRECT: Use Owner::update() — coordinates come from LocationPicker widget (frontend)
use ElanRegistry\Owner;
$owner = new Owner($userId);
$owner->update([
    'city'    => $city,
    'state'   => $state,
    'country' => $country,
    'lat'     => $lat,    // from LocationPicker widget
    'lon'     => $lon,    // from LocationPicker widget
]);
```

### Owner Search and Management Interface

```php
// ✅ CORRECT: Admin search functionality
public function searchOwners(string $searchTerm): array {
    $searchTerm = '%' . $searchTerm . '%';

    return $this->_db->query(
        "SELECT u.id, u.fname, u.lname, u.email,
                p.city, p.state, p.country
         FROM users u
         LEFT JOIN profiles p ON u.id = p.user_id
         WHERE u.fname LIKE ? OR u.lname LIKE ? OR u.email LIKE ?
            OR p.city LIKE ? OR p.state LIKE ?
         ORDER BY u.lname, u.fname",
        [$searchTerm, $searchTerm, $searchTerm,
         $searchTerm, $searchTerm]
    )->results();
}
```

### Data Quality Integration

```php
// ✅ CORRECT: Profile completeness scoring
public function getProfileQualityScore(): float {
    $owner = $this->data();
    $totalFields = 7;
    $completedFields = 0;

    if (!empty($owner->fname))
        $completedFields++;
    if (!empty($owner->lname))
        $completedFields++;
    if (!empty($owner->email))
        $completedFields++;
    if (!empty($owner->city))
        $completedFields++;
    if (!empty($owner->state))
        $completedFields++;
    if (!empty($owner->country))
        $completedFields++;
    if (!empty($owner->lat) && !empty($owner->lon))
        $completedFields++;

    return round(($completedFields / $totalFields) * 100, 1);
}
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

---

**Last Updated**: 2026-07-08 (v2.26.0 — Owner class rename, PSR-4 namespace)
**Applies to Versions**: v2.26.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Page Security and Access Control](Page-Security-and-Access-Control) | **Home**: [Home](Home) | **Next**: [Development-Patterns](Development-Patterns)
