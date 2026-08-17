# Page Security and Access Control

> **Last Updated**: 2026-07-01 | **Applies to**: v2.25.3+ | **UserSpice Version**: 6.x.x

This page covers UserSpice's comprehensive security model, including authentication, authorization, CSRF protection, and input validation.

## Security Philosophy: Defense in Depth

Elan Registry uses multiple overlapping security layers:

1. **Authentication**: Is the user who they claim to be?
2. **Authorization**: Does the user have permission to access this resource?
3. **CSRF Protection**: Is this request legitimate (not from a malicious site)?
4. **Input Validation**: Is the data in the expected format?
5. **Audit Logging**: Can we track who did what when?

Each layer is independent—if one fails, others catch the problem.

## The securePage() Function

**Purpose**: Core authentication and authorization check

**What It Does**:

1. Checks if user is logged in (if not, redirects to login)
2. Checks if page is registered in UserSpice
3. Checks if page exists in the codebase
4. Validates page is mapped to correct permission levels
5. Checks if current user has required permission
6. Logs denied access attempts to audit trail

**Signature**:

```php
securePage(string $php_self): bool
```

**Parameters**:

- `$php_self` - Script path from UserSpice (e.g., `/app/cars/details.php`)

**Returns**:

- `true` - User has access, page execution allowed
- `false` - User denied access, page execution should stop

**Usage**:

```php
if (!securePage($php_self)) {
    die();  // Stop execution
}
```

### How securePage() Works Internally

```text
User requests page
    ↓
securePage($php_self) called
    │
    ├─ Is user logged in?
    │  ├─ No? Redirect to login page
    │  └─ Yes? Continue
    │
    ├─ Does page exist in our code?
    │  ├─ No? Redirect to 404
    │  └─ Yes? Continue
    │
    ├─ Is page registered in UserSpice database?
    │  ├─ No? Log error, show 500
    │  └─ Yes? Continue
    │
    ├─ Does user have required permission level?
    │  ├─ No? Log to audit table, show 403 Forbidden
    │  └─ Yes? Return true
    │
    └─ Return true
```

### Common securePage() Scenarios

```php
// Scenario 1: Page open to all logged-in users
if (!securePage($php_self)) {
    die();
}
// Both admins and regular users can access

// Scenario 2: Page open to admins only
// (page registered with permission level 2 only)
if (!securePage($php_self)) {
    die();
}

// Scenario 3: Feature-level access control
// (page is accessible but some features hidden)
if (!securePage($php_self)) {
    die();
}

if (!hasPerm([2])) {  // Only admins
    // Show limited version of page
}

// Scenario 4: Data-level access control
// (verify user owns the resource)
$carId = (int) Input::get('id');
$car = new Car($carId);

if ((int)$user->data()->id !== (int)$car->data()->owner_id && !hasPerm([2])) {
    // User doesn't own car and isn't admin
    die('Forbidden');
}
```

## Understanding Permissions (Non-Hierarchical)

### Key Concept: Permissions Are NOT Hierarchical

**Incorrect Understanding** (❌ Don't Think This Way):

```text
User Level 1 (Regular User)
  ├─ Can do basic stuff
  └─ CANNOT do admin stuff

Admin Level 2 (Admin)
  ├─ Can do everything User can do
  └─ Can do admin stuff too
```

**Correct Understanding** (✅ Think This Way):

```text
Permission Level 1 (User)
  - Independent permission set: view cars, edit own cars, etc.

Permission Level 2 (Admin)
  - Independent permission set: manage all cars, manage users, etc.

Permission Level 3 (Editor)
  - Independent permission set: edit and verify cars, etc.
```

### Why Non-Hierarchical?

Permission levels are **independent access categories**, not a hierarchy:

- A User might be able to export data but not verify cars
- An Editor might be able to verify cars but not delete them
- An Admin might need special permission to access financial reports

Each page can require different combinations of permissions.

### Default Permission Levels

| Level | Name | Purpose |
| ------- | ------ | --------- |
| 0 | Public | No login required |
| 1 | User | Car owners and regular users |
| 2 | Administrator | Full system access, user management |
| 3 | Editor | Verify and edit cars, manage transfers |

`isRegistryAdmin()` is `hasPerm([2, 3])` — despite the name it admits **both**
administrators and editors. Admin-only code uses UserSpice's `isAdmin()`, which
matches level 2 only. See
[UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control#permission-levels)
for the authoritative table.

Custom permission levels can be created in UserSpice Admin.

## The hasPerm() Function

**Purpose**: Check if current user has specific permissions

**Signature**:

```php
hasPerm(array $permissions, ?int $userId = null): bool
```

**Parameters**:

- `$permissions` - Array of permission level IDs to check (e.g., `[2, 3]`)
- `$userId` - Optional: check specific user (defaults to current user)

**Returns**:

- `true` - User has at least one of the specified permissions
- `false` - User has none of the specified permissions

**Usage Examples**:

```php
// Check if current user is admin or editor
if (!hasPerm([2, 3])) {
    die('Access denied');
}

// Check if current user is admin only
if (!hasPerm([2])) {
    die('Admin only');
}

// Check if specific user is admin
if (hasPerm([2], $userId)) {
    // User $userId is admin
}

// Conditional feature display
<?php if (hasPerm([2, 3])): ?>
    <a href="admin.php">Admin Panel</a>
<?php endif; ?>

// Feature-level access control in page logic
if (hasPerm([2])) {
    // Show delete button
    echo '<button>Delete Car</button>';
} else if (hasPerm([1])) {
    // Show request transfer button
    echo '<button>Request Transfer</button>';
}
```

### hasPerm() vs securePage()

| Check | Purpose | When Used |
| ------- | --------- | ----------- |
| `securePage()` | Page-level access | After template prep, once per page |
| `hasPerm()` | Feature-level access | Within page logic, multiple times |

**Example**: Page registration vs inline checks

```php
<?php
// After securePage, ALL logged-in users can access this page
if (!securePage($php_self)) {
    die();
}

// But some features are admin-only
?>

<div class="container">
    <!-- Available to all users -->
    <h1>Car Registry</h1>

    <!-- Admin-only section -->
    <?php if (hasPerm([2])): ?>
        <div class="admin-section">
            <h2>Admin Tools</h2>
            <a href="manage-users.php">Manage Users</a>
        </div>
    <?php endif; ?>
</div>
```

## Access Control Patterns

### Pattern 1: Page-Level Access

**When**: Entire page is restricted to certain users

**Example**: Admin panel only admins can see

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Page is registered in UserSpice with permission level 2 only
if (!securePage($php_self)) {
    die();
}

// All code here is admin-only
$users = $db->query("SELECT * FROM users")->results();
?>

<h1>User Management</h1>
<table>
    <?php foreach ($users as $u): ?>
        <tr>
            <td><?=$u->username?></td>
            <td><?=$u->email?></td>
        </tr>
    <?php endforeach; ?>
</table>

<?php
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

### Pattern 2: Feature-Level Access

**When**: Page is accessible to multiple permission levels, but some features are restricted

**Example**: Car listing page shows all cars, but edit button only for admin/owner

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Page is open to all logged-in users
if (!securePage($php_self)) {
    die();
}

// Get cars
$cars = $db->query("SELECT * FROM cars LIMIT 10")->results();
?>

<h1>My Cars</h1>
<table>
    <?php foreach ($cars as $car): ?>
        <tr>
            <td><?=$car->model_name?> (<?=$car->chassis?>)</td>
            <td>
                <!-- View always available -->
                <a href="details.php?id=<?=$car->id?>">View</a>

                <!-- Edit only for admin or owner -->
                <?php if (hasPerm([2, 3]) || (int)$car->owner_id === (int)$user->data()->id): ?>
                    <a href="edit.php?id=<?=$car->id?>">Edit</a>
                <?php endif; ?>

                <!-- Delete only for admin -->
                <?php if (hasPerm([2])): ?>
                    <a href="#" onclick="deleteCar(<?=$car->id?>)">Delete</a>
                <?php endif; ?>
            </td>
        </tr>
    <?php endforeach; ?>
</table>

<?php
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

### Pattern 3: Data-Level Access

**When**: User can access the page, but only data they own or manage

**Example**: User can edit only their own profile

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

if (!securePage($php_self)) {
    die();
}

// Get car ID
$carId = (int) Input::get('id');
$car = new Car($carId);

// User can edit if:
// 1. They own the car, OR
// 2. They are admin/editor
$isOwner = (int)$car->data()->owner_id === (int)$user->data()->id;
$isAdmin = hasPerm([2, 3]);

if (!$isOwner && !$isAdmin) {
    // User can view but not edit
    echo "You do not have permission to edit this car.";
    die();
}

// Process form
if ($method === 'POST') {
    $car->update([
        'id' => $carId,
        'body_color' => Input::sanitize('body_color'),
    ]);
}

?>

<h1>Edit Car</h1>
<form method="POST">
    <?=Token::generate('edit_car')?>
    <!-- form fields -->
</form>

<?php
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

### Pattern 4: Combined Approach (Recommended)

**When**: Using multiple layers of access control

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Layer 1: Page-level authentication
if (!securePage($php_self)) {
    die();
}

// Layer 2: Get resource and check ownership
$carId = (int) Input::get('id');
$car = new Car($carId);

if (!$car->exists()) {
    ApiResponse::notFound('Car not found')->send();
}

// Layer 3: Data-level authorization
$isOwner = (int)$car->data()->owner_id === (int)$user->data()->id;
$isAdmin = hasPerm([2, 3]);

if (!$isOwner && !$isAdmin) {
    ApiResponse::forbidden('You do not have permission to edit this car')->send();
}

// Layer 4: Feature-level authorization
if ($method === 'POST') {
    // All layers passed, process request
    Token::check('edit_car');  // CSRF check

    try {
        $car->update([
            'id' => $carId,
            'body_color' => Input::sanitize('body_color'),
        ]);
        ApiResponse::success('Car updated successfully')
            ->withLogging((int)$user->data()->id, LogCategories::LOG_CATEGORY_CAR_EDIT,
                "Updated car $carId")
            ->send();
    } catch (Exception $e) {
        ApiResponse::serverError('Update failed: ' . $e->getMessage())->send();
    }
}

?>

<!-- Layer 5: UI-level visibility -->
<div class="container">
    <h1><?=$car->data()->model_name?></h1>

    <?php if ($isAdmin || $isOwner): ?>
        <form method="POST">
            <?=Token::generate('edit_car')?>
            <!-- form fields -->
        </form>
    <?php else: ?>
        <p>View-only mode</p>
    <?php endif; ?>
</div>

<?php
require_once $abs_us_root . $us_url_root . 'users/includes/template/page_footer.php';
?>
```

## CSRF Protection

**Purpose**: Prevent Cross-Site Request Forgery attacks

**How It Works**:

1. Server generates unique token for form/session
2. Token embedded in form as hidden field
3. User submits form with token
4. Server validates token matches session
5. If token doesn't match, request is rejected

### Using CSRF Tokens in Forms

**Generate Token**:

```php
<?=Token::generate('form_name')?>
```

**Example Form**:

```html
<form method="POST">
    <?=Token::generate('edit_car')?>
    <input type="text" name="body_color" required>
    <button type="submit">Save</button>
</form>
```

**Validate Token**:

```php
<?php
if ($method === 'POST') {
    // Check token before processing form
    Token::check('edit_car');  // Throws if invalid

    // Process form data
    $color = Input::sanitize('body_color');
}
?>
```

**AJAX Requests**:

```javascript
// ElanRegistryAPI handles CSRF automatically
ElanRegistryAPI.post('/app/api/cars/save.php', {
    id: carId,
    body_color: 'Blue'
}, {
    onSuccess: function(response) {
        console.log(response.message);
    }
});
```

### CSRF Token Lifetime

- Tokens expire with session (default: 24 hours)
- Multiple forms can use same token name
- Each page request gets new token
- Old tokens are still valid (10 previous tokens kept)

### What NOT to Do with CSRF ⚠️

```php
// ❌ WRONG - Don't skip CSRF check for "just this form"
if ($method === 'POST') {
    // Process form - NO TOKEN CHECK!
    $car->update($_POST);
}

// ❌ WRONG - Don't check token after processing
if ($method === 'POST') {
    $car->update($_POST);  // Process first
    Token::check('edit_car');  // Check too late!
}

// ✅ CORRECT - Always check token first
if ($method === 'POST') {
    Token::check('edit_car');  // Check first
    $car->update(Input::sanitize('body_color'));  // Then process
}
```

## Input Validation and Sanitization

### UserSpice Input Helpers

**Safe Input Retrieval**:

```php
// Get and sanitize in one step (RECOMMENDED)
$color = Input::sanitize('body_color');

// Just get (unsafe, don't use in HTML/SQL)
$raw = Input::get('body_color');

// With default value
$status = Input::get('status') ?? 'active';
```

**Input Validation**:

```php
// Check if value is valid integer
$carId = (int) Input::get('id');

// Check if email format is valid
$email = filter_var(Input::get('email'), FILTER_VALIDATE_EMAIL);

// Check required fields
if (empty(Input::get('chassis'))) {
    die('Chassis is required');
}
```

### Prepared Statements (Preventing SQL Injection)

**WRONG ❌ - Never build SQL with string concatenation**:

```php
$carId = Input::get('id');
// SQL INJECTION RISK!
$result = $db->query("SELECT * FROM cars WHERE id = $carId");
```

**CORRECT ✅ - Always use prepared statements**:

```php
$carId = (int) Input::get('id');

// UserSpice DB class uses prepared statements
$result = $db->query("SELECT * FROM cars WHERE id = ?", [$carId]);

// Or with named parameters
$result = $db->query(
    "SELECT * FROM cars WHERE id = :id",
    [':id' => $carId]
);
```

### XSS Prevention (Cross-Site Scripting)

**WRONG ❌ - Never output raw user input**:

```php
<h1><?=$car->notes?></h1>  <!-- Could contain <script> tags! -->
```

**CORRECT ✅ - Always escape output**:

```php
<h1><?=htmlspecialchars($car->notes)?></h1>  <!-- Safe -->
<?=htmlspecialchars($car->notes, ENT_QUOTES, 'UTF-8')?>  <!-- Extra safe -->
```

**In Attributes**:

```html
<!-- WRONG -->
<a href="<?=$url?>">Link</a>

<!-- CORRECT -->
<a href="<?=htmlspecialchars($url, ENT_QUOTES, 'UTF-8')?>">Link</a>
```

### Content Security Policy

Elan Registry includes security headers to prevent XSS:

**Configured in**: `/usersc/includes/security_headers.php`

Example:

```php
header("Content-Security-Policy: default-src 'self'");
header("X-Content-Type-Options: nosniff");
header("X-Frame-Options: SAMEORIGIN");
header("X-XSS-Protection: 1; mode=block");
```

## Audit Logging

### Log User Actions

**Using logger()** function:

```php
logger(
    (int)$user->data()->id,
    LogCategories::LOG_CATEGORY_CAR_EDIT,
    "Updated car $carId: changed color from Red to Blue"
);
```

**Available Log Categories**:

- `LogCategories::LOG_CATEGORY_LOGIN` - User login
- `LogCategories::LOG_CATEGORY_LOGOUT` - User logout
- `LogCategories::LOG_CATEGORY_CAR_CREATE` - Car created
- `LogCategories::LOG_CATEGORY_CAR_EDIT` - Car edited
- `LogCategories::LOG_CATEGORY_CAR_DELETE` - Car deleted
- `LogCategories::LOG_CATEGORY_TRANSFER_REQUEST` - Transfer requested
- `LogCategories::LOG_CATEGORY_ERROR` - Error occurred

See [LOG_CATEGORIES.md](https://github.com/elan-registry/registry/blob/main/docs/development/LOG_CATEGORIES.md) for complete list.

### Denied Access Logs

When access is denied:

- Logged to `audit` table automatically
- Includes user ID, timestamp, page, IP address
- Can be reviewed in UserSpice Admin panel

**Query denied accesses**:

```php
$deniedAttempts = $db->query(
    "SELECT * FROM audit WHERE action = 'DENIED' ORDER BY timestamp DESC LIMIT 100"
)->results();
```

### IP Tracking

Logged with every action:

```php
logger(
    (int)$user->data()->id,
    LogCategories::LOG_CATEGORY_LOGIN,
    "Login from $remote_addr"
);
```

## Master Account Override

**User ID = 1** has special privileges:

- Can access ANY page regardless of permissions
- Can perform ANY action
- Can bypass permission checks

This is the "master account" used for emergency access.

### Finding Master Account

```php
// Check if current user is master
if ((int)$user->data()->id === 1) {
    // Master account - has all access
}

// Find master account
$master = $db->query("SELECT * FROM users WHERE id = 1")->first();
```

⚠️ **WARNING**: Protect this account carefully. If compromised, entire system is compromised.

## Security Checklist for Pages

When creating a new protected page, verify:

- [ ] Page calls `securePage($php_self)` after template prep
- [ ] Page is registered in UserSpice Admin → Page Management
- [ ] Permission levels are correctly assigned in admin panel
- [ ] All user input is validated with `Input::sanitize()` or type casting
- [ ] All database queries use prepared statements (parameterized)
- [ ] All output is escaped with `htmlspecialchars()`
- [ ] All forms include CSRF token from `Token::generate()`
- [ ] All forms validate token with `Token::check()` before processing
- [ ] All actions are logged with `logger()`
- [ ] No direct access to `$_SERVER` (use validated globals instead)
- [ ] No direct access to `$_POST`, `$_GET` (use `Input::get()`)
- [ ] Exception classes are used for error handling
- [ ] ApiResponse is used for AJAX endpoints

## Troubleshooting Security Issues

### "Access Denied" but user should have access

1. Check user permission level in UserSpice Admin → Users
2. Check page's required permission in Page Management
3. Check if page is actually registered
4. Check for inline `hasPerm()` blocks blocking access

### Form validation failing mysteriously

1. Check CSRF token is generated: `<?=Token::generate('form_name')?>`
2. Check CSRF is validated: `Token::check('form_name')`
3. Check token name matches exactly (case-sensitive)
4. Check form method is POST

### SQL errors in database queries

1. Use prepared statements: `$db->query("... WHERE id = ?", [$id])`
2. Don't concatenate values into SQL: `"WHERE id = $id"` ❌
3. Check parameter order matches values array
4. Quote table/column names when needed: `` `table_name` ``

### Users seeing each other's data

1. Implement data-level access checks (Pattern 3 above)
2. Verify permission checks before returning data
3. Check database triggers aren't copying wrong data
4. Review database queries for missing WHERE clauses

---

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Understanding the Page Framework](Understanding-the-Page-Framework) | **Home**: [Home](Home) | **Next**: [Customization-and-Integration-Patterns](Customization-and-Integration-Patterns)
