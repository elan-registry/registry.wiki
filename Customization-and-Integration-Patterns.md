# Customization and Integration Patterns

This page explains how to safely customize and extend Elan Registry using established patterns.

## The Philosophy: Safe Customization

Elan Registry is built to be customizable without breaking when UserSpice updates. The key is understanding where to put code:

```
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
// /usersc/classes/Car.php
class Car {
    private $_db;
    private $_data;

    public function __construct(?int $id = null) {
        $this->_db = DB::getInstance();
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
- Extend `DB::getInstance()` for database access (never direct queries)
- Throw custom exceptions for errors
- Use `logger()` for audit trail
- Validate and sanitize input in the class

### 2. Custom Helper Functions

**Location**: `/usersc/includes/custom_functions.php`

**Purpose**: Reusable utility functions

**Pattern**:
```php
// Get user with profile data
function getUserWithProfile(int $userId): ?object {
    global $db;
    return $db->query(
        "SELECT u.*, p.city, p.state, p.country, p.lat, p.lon, p.website
         FROM users u
         LEFT JOIN profiles p ON u.id = p.user_id
         WHERE u.id = ?",
        [$userId]
    )->first();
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

**Location**: `/usersc/templates/ElanRegistry/`

**Purpose**: Site branding and layout customization

**Available Templates**:
- `header.php` - Page header with logo and meta tags
- `navigation.php` - Navigation menu
- `footer.php` - Page footer
- `container_open.php` - Container div start
- `container_close.php` - Container div end
- `/assets/` - CSS and JavaScript

**Pattern**:
```php
// /usersc/templates/ElanRegistry/header.php
// Override UserSpice default header
?>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title><?=$pageTitle ?? 'Lotus Elan Registry'?></title>
    <link rel="stylesheet" href="<?=$current_origin?>/usersc/templates/ElanRegistry/assets/style.css">
</head>
<body>
    <header>
        <img src="<?=$current_origin?>/logo.png" alt="Logo">
        <h1>Lotus Elan Registry</h1>
    </header>
```

**Key Points**:
- Copy from `/users/templates/` default if needed
- Use validated globals for URLs
- Include security headers in header.php
- Keep templates simple (logic in pages/classes)

### 5. Plugin System

**Location**: `/usersc/plugins/`

**Purpose**: Add functionality without modifying core files

**Structure**:
```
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

**Pattern 1: Quick lookup**
```php
// Get user with profile data (single query, recommended)
$owner = getUserWithProfile($userId);
echo $owner->fname;      // User field
echo $owner->city;       // Profile field
```

**Pattern 2: Full object**
```php
// Use ElanRegistryOwner class for business logic
$owner = new ElanRegistryOwner($userId);
$ownerData = $owner->data();

// Check existence
if (!$owner->exists()) {
    // User not found
}

// Get owned cars
$cars = $owner->getCarsOwned();
```

**Why?**
- `getUserWithProfile()` is faster for simple lookups
- `ElanRegistryOwner` provides more methods and validation
- Choose based on what you need

### Updating Owner Data

**Pattern: Always update source, triggers handle sync**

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

### Geocoding Addresses

**Built-in Pattern**: Automatic location geocoding

**How it works**:
1. Owner updates location (city, state, country)
2. System calls Google Maps API
3. Coordinates automatically populated
4. Admin interface shows success/failure feedback

**Using the API**:
```php
// Static method for geocoding
$result = ElanRegistryOwner::geocodeAddress(
    'Portland',      // city
    'Oregon',        // state
    'United States'  // country
);

// Result contains coordinates
if (!empty($result)) {
    // $result = ['lat' => 45.5152, 'lon' => -122.6784]
}
```

**Configuration**:
- API key stored in settings: `elan_google_geo_key`
- Coordinates rounded to 4 decimal places (~11 meter accuracy)
- Failed requests logged for troubleshooting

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
    Token::check('edit_car');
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
    Token::check('edit_car');

    // Then process form
    $car->update([...]);
}
?>

<!-- Generate token in form -->
<form method="POST">
    <?=Token::generate('edit_car')?>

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
    $color = Input::sanitize('body_color');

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
    $car->update(['body_color' => Input::sanitize('body_color')]);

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
❌ Build custom JOINs (use helper functions like `getUserWithProfile()`)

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
        Token::check('edit_car');

        $color = Input::sanitize('body_color');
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

---

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Page Security and Access Control](Page-Security-and-Access-Control) | **Home**: [Home](Home) | **Next**: [Development-Patterns](Development-Patterns)
