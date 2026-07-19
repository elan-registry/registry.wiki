# Quick Reference Guide

This page contains code snippets and patterns for common tasks in Elan Registry development. Use this as a quick lookup when you remember what you need to do but need to see the exact syntax.

For detailed explanations of these patterns, see the main documentation pages.

## Authentication

### Check if User Is Logged In

```php
if (!$user->isLoggedIn()) {
    // User not authenticated
    $user->redirect('login');
}
```

### Get Current User ID

```php
$userId = currentUserId(); // throws RuntimeException if not logged in
$userEmail = $user->data()->email;
```

### Get User Data (Better Way)

```php
// Use helper function to get user + profile data
$userData = getUserWithProfile($userId);
echo $userData->city;    // From profile
echo $userData->email;   // From users table
```

### Logout User

```php
$user->logout();
$user->redirect('login');
```

## Permissions

### Check User Permission

```php
// Check if user has permission level 2 (Admin)
if (!hasPerm([2])) {
    die('Access denied');
}
```

### Check Multiple Permissions

```php
// User must have level 2 OR level 3
if (!hasPerm([2, 3])) {
    die('Access denied');
}
```

### Check Permission and Show Feature

```php
// Page is accessible but feature is restricted
if (!securePage($php_self)) {
    die();
}

// Show advanced features only for admins
if (hasPerm([2])) {
    echo '<button>Delete User</button>';
}
```

### Get Current User Permission Level

```php
$permLevel = (int) $user->data()->permissions;
```

## Forms and CSRF Protection

### Create Form with CSRF Token

```php
<form method="POST" action="process.php">
    <?= Token::generate('form_action') ?>
    <input type="text" name="username" required>
    <button type="submit">Submit</button>
</form>
```

### Validate CSRF Token in Handler

```php
<?php
if ($_POST) {
    if (!Token::check('form_action')) {
        die('CSRF token validation failed');
    }

    // Safe to process form — use Input::raw() for DB storage
    $username = Input::raw('username');
}
?>
```

### AJAX Request

All AJAX endpoints use `ElanRegistryAPI` (JS) and `ApiResponse` (PHP):

```javascript
const api = new ElanRegistryAPI();

try {
    const result = await api.post('app/api/cars/save.php', {
        car_id: 123,
        year: 1965
    });
    NotificationHelper.show(result.message, 'success');
} catch (error) {
    NotificationHelper.show(error.message, 'error');
}
```

See [ERROR_HANDLING.md](https://github.com/elan-registry/registry/blob/master/docs/development/ERROR_HANDLING.md) for full documentation.

## Input Handling

### Get Input

```php
// Always use Input::raw() for database storage
// Input::get() HTML-encodes values, causing double-encoding when stored then rendered
$name = Input::raw('full_name');
$email = Input::raw('email');

// Integer inputs — cast immediately
$id = (int) Input::raw('id');
$count = (int) Input::raw('quantity');

// Check if field was submitted
if (Input::existsPost('submit')) { ... }
if (Input::existsGet('id')) { ... }
```

### Validate Required Fields

```php
$errors = [];

if (empty(Input::raw('email'))) {
    $errors[] = 'Email is required';
}

if ((int) Input::raw('id') < 1) {
    $errors[] = 'Invalid ID';
}

if (!empty($errors)) {
    foreach ($errors as $error) {
        usError($error);
    }
}
```

### Type Casting from Database

```php
// PDO returns integers as strings in some configurations — always cast
$userId = dbInt($row, 'user_id');   // throws if null/zero/invalid
$carId = dbInt($car, 'id');
$price = (float) $result->first()->total;
$isActive = (bool) $row->active;
```

## Database Operations

### Query Database Safely

```php
// Use prepared statements - values are parameterized
$result = $db->query(
    "SELECT * FROM cars WHERE owner_id = ? AND active = ?",
    [$userId, 1]
);
```

### Get Single Row

```php
$car = $db->query(
    "SELECT * FROM cars WHERE id = ?",
    [$carId]
)->first();

if ($car) {
    echo $car->model_name;
}
```

### Get All Rows

```php
$cars = $db->query(
    "SELECT * FROM cars WHERE owner_id = ? ORDER BY created_at DESC",
    [$userId]
)->results();

foreach ($cars as $car) {
    echo $car->model_name;
}
```

### Insert Data

```php
$db->insert('cars', [
    'owner_id' => $userId,
    'model_name' => 'Elan SE',
    'chassis' => '45/0123A',
    'created_at' => date('Y-m-d H:i:s')
]);
```

### Update Data

```php
$db->update('cars', $carId, [
    'model_name' => 'Updated Model',
    'status' => 'active'
]);
```

### Count Records

```php
$count = $db->query(
    "SELECT COUNT(*) as total FROM cars WHERE owner_id = ?",
    [$userId]
)->first()->total;
```

## Page Security

### Protect a Page

```php
<?php
require_once '../../users/init.php';

// Verify user has access
if (!securePage($php_self)) {
    die();
}

// Rest of page code...
?>
```

### Check Page Permission

```php
if (!securePage($php_self)) {
    die('You do not have permission to access this page');
}
```

### Verify Data Ownership

```php
// After getting car from database
$car = $db->query("SELECT * FROM cars WHERE id = ?", [$carId])->first();

// Check current user owns this car
if ((int)$car->owner_id !== (int)$user->data()->id) {
    die('You do not own this car');
}
```

## Messages and Feedback

### Display Error Messages

```php
$errors = [];

if (empty($email)) {
    $errors[] = 'Email is required';
}

if (!empty($errors)) {
    foreach ($errors as $error) {
        usError($error);
    }
}

sessionValMessages($errors, $successes, null);
```

### Display Success Messages

```php
$successes = [];
$successes[] = 'Car saved successfully';

foreach ($successes as $success) {
    usSuccess($success);
}

sessionValMessages($errors, $successes, null);
```

### Logging for Audit Trail

```php
logger($userId, LogCategories::LOG_CATEGORY_ACTION, "User created car: {$carData->chassis}");
logger($userId, LogCategories::LOG_CATEGORY_ERROR, "Failed to upload image: {$errorMessage}");
```

## Class Usage

### Using the Car Class

```php
// Create new car object
$car = new Car($carId);

if ($car->exists()) {
    $data = $car->data();
    echo $data->model_name;
}
```

### Using the Owner Class

```php
use ElanRegistry\Owner;
$owner = new Owner($userId);
$data = $owner->data();
echo $data->city;
```

### Using DB Singleton

```php
// Get database instance (always use this, never create new DB())
$db = DB::getInstance();

$result = $db->query(
    "SELECT * FROM cars WHERE id = ?",
    [$carId]
);
```

## Server Variables

### Use Validated Server Globals

```php
// After init.php, these are safe to use:
if ($is_https) {
    // Page is HTTPS
}

$url = $current_url;           // Full URL with query string
$origin = $current_origin;      // scheme://host only
$method = $method;              // GET, POST, etc
$clientIp = $remote_addr;       // Client IP
```

### DO NOT Use Raw $_SERVER

```php
// WRONG - avoid these
$host = $_SERVER['HTTP_HOST'];
$method = $_SERVER['REQUEST_METHOD'];
$url = $_SERVER['REQUEST_URI'];

// RIGHT - use validated globals after init.php
$url = $current_url;
$method = $method;
```

## Common Patterns

### Find and Display User

```php
$user = $db->query(
    "SELECT * FROM users WHERE id = ?",
    [$userId]
)->first();

if ($user) {
    echo htmlspecialchars($user->fname);  // Safe HTML output
} else {
    usError('User not found');
}
```

### List Items with Permission Filter

```php
if (!securePage($php_self)) {
    die();
}

$cars = $db->query(
    "SELECT * FROM cars WHERE owner_id = ?",
    [$user->data()->id]
)->results();

foreach ($cars as $car) {
    echo '<li>' . htmlspecialchars($car->chassis) . '</li>';
}
```

### Verify Ownership Before Action

```php
$carId = (int) Input::get('id');
$car = $db->query("SELECT * FROM cars WHERE id = ?", [$carId])->first();

if (!$car) {
    usError('Car not found');
} elseif ((int)$car->owner_id !== (int)$user->data()->id && !hasPerm([2])) {
    usError('You do not have permission to edit this car');
} else {
    // Safe to proceed with action
    $db->update('cars', $carId, [...]);
    usSuccess('Car updated');
}
```

### Create Record with Validation

```php
$errors = [];
$carData = [];

// Validate and collect input
$carData['model_name'] = Input::sanitize('model_name');
if (empty($carData['model_name'])) {
    $errors[] = 'Model name is required';
}

$carData['owner_id'] = (int) $user->data()->id;

// Create if valid
if (empty($errors)) {
    $car = new Car();
    if ($car->create($carData)) {
        usSuccess('Car created successfully');
    } else {
        usError('Failed to create car');
    }
} else {
    foreach ($errors as $error) {
        usError($error);
    }
}

sessionValMessages($errors, [], null);
```

## Database Migrations

```bash
composer migrate              # Apply all pending migrations
composer migrate:status       # List pending and applied migrations
composer migrate:dry-run      # Preview what would be applied
composer migrate:rollback     # Roll back most recent migration
vendor/bin/phinx create MyMigrationName  # Create new migration (auto-named with timestamp)
```

Migration files live in `database/migrations/`. See `Database-Migrations-and-Deployment.md` for full workflow.

## References

- **Full Documentation**: [Home](Home)
- **Database Operations**: [Database Documentation](https://github.com/elan-registry/registry/blob/master/docs/development/DATABASE.md)
- **Function Reference**: [USERSPICE_FUNCTIONS.md](https://github.com/elan-registry/registry/blob/master/docs/development/USERSPICE_FUNCTIONS.md)
- **Security**: [Page Security and Access Control](Page-Security-and-Access-Control)
- **Classes**: [CLASSES.md](https://github.com/elan-registry/registry/blob/master/docs/development/CLASSES.md)

---

**Last Updated**: 2026-07-08 (v2.26.0 — Owner class rename)
**Applies to Versions**: v2.26.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Developer-Tools](Developer-Tools) | **Home**: [Home](Home) | **Next**: [Troubleshooting-Guide](Troubleshooting-Guide)
