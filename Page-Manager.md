# Page Manager

Page Manager is the system that registers application pages and controls their access levels. It's the bridge between the physical files on your server and the UserSpice security system.

## What Is Page Registration?

Page registration is the process of telling UserSpice about your pages so it can enforce access control on them. When you register a page, you tell the system:

- Where the page's file is located
- What name to display for it
- Whether it should be public or private
- What permission level is required to access it
- Optional: What language key to use for translations

### Page Manager Interface

The Page Manager admin dashboard shows all registered pages:

<img width="1611" height="530" alt="Screenshot 2026-02-03 at 8 28 44 AM" src="https://github.com/user-attachments/assets/3379670c-2c26-462a-add0-cfc64ad15985" />

## Why Pages Need Registration

UserSpice doesn't automatically know about every PHP file on your server. Registration accomplishes two things:

1. **Access Control**: Once a page is registered as private, UserSpice enforces a permission check. Visitors without the required permission level get blocked automatically.

2. **System Awareness**: The admin dashboard and system features can report on registered pages, show them in menus, and include them in audit logs.

**Key principle**: An unregistered page loads normally without access control. A registered private page enforces the permission system.

## Page Registration Metadata

When you register a page, you define:

| Field | Purpose | Example |
| ------- | --------- | --------- |
| **ID** | System identifier | 1, 2, 3, etc. |
| **Filesystem Path** | Where the file is located | `pages/admin/users.php` |
| **Display Name** | Human-readable page name | "Manage Users" |
| **Language Key** | i18n identifier (optional) | `page_manage_users` |
| **Access Level** | Public or Private | Private |
| **Permission Level** | Minimum required (if private) | 2 (admin only) |

### Understanding Each Field

**Filesystem Path**: The relative path from your application root. For example:

- `app/cars/list.php` - Public catalog page
- `app/admin/manage.php` - Admin management page
- `account/profile.php` - User profile page

**Display Name**: What administrators see in the Page Manager interface. Keep it clear and descriptive:

- ✅ "Car Registry Admin Dashboard"
- ❌ "dashboard"
- ✅ "Manage Owners"
- ❌ "mgmt"

**Language Key**: Optional identifier used for internationalization (i18n). If you implement multi-language support, this key connects to translation strings:

```text
Language Key: page_cars_list
Translation (English): "Car Listing"
Translation (Spanish): "Listado de Autos"
```

**Access Level (Public or Private)**:

- **Public**: Anyone can access, no permission check
- **Private**: Only users with required permission level can access

**Permission Level** (for private pages):

- Numeric value (0, 1, 2, etc.)
- User's permission must be >= this level to access
- Common scheme: 0=user, 1=moderator, 2=admin

## How Page Manager Works

### Registering Pages

**In the Dashboard**:

1. Access UserSpice Admin > Page Manager
2. Click "Add Page" or similar action
3. Fill in the metadata fields
4. Save

**Via Code** (if your custom setup supports it):

```php
// Pseudo-code example
$pageManager->register([
    'path' => 'app/cars/details.php',
    'display_name' => 'Car Details',
    'language_key' => 'page_car_details',
    'access_level' => 'private',
    'permission_level' => 0  // Any authenticated user
]);
```

### Monitoring Folders

Page Manager can monitor specific folders to automatically detect pages. When a folder is monitored:

- UserSpice scans the folder for PHP files
- New files can be automatically detected
- The page must be added to the root configuration's "path array" to be monitored

**The Path Array**: In `/z_us_root.php`, certain folder paths are registered for monitoring:

```php
// Example from z_us_root.php (conceptual)
$pages_to_monitor = [
    'app/cars/',
    'app/owners/',
    'app/admin/',
];
```

Any page in these folders can be registered through Page Manager's folder monitoring feature.

### Access Control Enforcement

When a user accesses a registered page:

```text
Page request arrives
         ↓
Is page registered?
         ├─ NO → Load page normally (no permission check)
         └─ YES → Is it Private?
                  ├─ NO → Load page (it's public)
                  └─ YES → Check user permission level
                           ├─ Sufficient? → Load page
                           └─ Insufficient? → Block access
```

In code, you enforce this with the `securePage()` function:

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Check if page is accessible to current user
if (!securePage($php_self)) {
    // User doesn't have permission, exit
    die();
}

// Code here only runs if user is authorized
?>
```

### Setting Page Permissions

Individual page permissions are configured through the Page Permissions dialog:

<img width="1641" height="629" alt="Screenshot 2026-02-03 at 8 28 55 AM" src="https://github.com/user-attachments/assets/77655572-cebf-4fb5-9e98-a37f9e80b826" />

## Public vs. Private Pages: Patterns in Elan Registry

### Public Pages (Accessible to Everyone)

These pages don't require login:

| Page | Example Path | Access | Purpose |
| ------ | -------------- | -------- | --------- |
| Home | `index.php` | Public | Landing page |
| Car Catalog | `app/cars/catalog.php` | Public | Browse all cars |
| Car Details | `app/cars/details.php?id=123` | Public | View car information |
| Owner Profiles | `app/owners/profile.php?id=456` | Public | View owner information |
| Registration | `users/register.php` | Public | Create new account |
| Login | `users/login.php` | Public | Authenticate |

Users can browse these without logging in.

### Private Pages (Require Authentication/Permission)

These pages enforce access control:

| Page | Min. Permission | Purpose |
| ------ | ----------------- | --------- |
| My Cars (owner view) | 0 (any user) | Owner's car list |
| Edit Car | 0 (any user) | Owner edits their car |
| My Account | 0 (any user) | User settings |
| Admin Dashboard | 2 (admin only) | System administration |
| Manage Users | 2 (admin only) | User management |
| Permission Settings | 2 (admin only) | Security configuration |

## Page Registration in Elan Registry

### Example: Car Management Page

When developers create a new car management page, an administrator might register it like this:

```text
Filesystem Path:    app/cars/manage.php
Display Name:       Manage Cars
Language Key:       page_manage_cars
Access Level:       Private
Permission Level:   2 (admin only)
```

Result: Only administrators (permission level 2) can access this page. Anonymous users and regular users are blocked.

### Example: Car Listing Page

For the public catalog:

```text
Filesystem Path:    app/cars/list.php
Display Name:       Car Listing
Language Key:       page_cars_list
Access Level:       Public
Permission Level:   (not applicable)
```

Result: Anyone can view this page, no permission check enforced.

### Example: Owner Dashboard (Mixed Access)

For a page accessible to owners but with some admin features:

```text
Filesystem Path:    app/owners/dashboard.php
Display Name:       Owner Dashboard
Language Key:       page_owner_dashboard
Access Level:       Private
Permission Level:   0 (any authenticated user)
```

The page code itself checks permissions for specific features:

```php
<?php
if (!securePage($php_self)) {
    die();  // Must be logged in
}

// Show owner's cars
$cars = $db->query(
    "SELECT * FROM cars WHERE owner_id = ?",
    [(int)$user->data()->id]
)->results();

// Show admin-only button if user is admin
if (hasPerm([2])) {
    echo '<a href="admin-export.php">Export Registry</a>';
}
?>
```

## Language Keys and Internationalization

Language keys connect pages to translation strings. If you implement multi-language support, define keys for all user-facing pages.

### Naming Convention

Language keys use a consistent format:

```text
page_<section>_<action>
```

Examples:

- `page_cars_list` - Car listing page
- `page_cars_details` - Car details page
- `page_owners_profile` - Owner profile page
- `page_admin_dashboard` - Admin dashboard
- `page_admin_users` - User management

### Using Language Keys in Templates

When rendering pages, use the key instead of hardcoding text:

```php
<?php
// Get display name from language system
$pageTitle = label($pageLanguageKey) ?? 'Car Catalog';
?>
<h1><?=$pageTitle?></h1>
```

The `label()` function looks up the translation for the page's language key, supporting multiple languages automatically.

## Folder Monitoring and the Path Array

### How Folder Monitoring Works

If Page Manager monitors a folder, it can detect new PHP files added to that folder:

1. Admin configures folder monitoring for `app/cars/`
2. Page Manager scans the folder
3. New files are detected (e.g., `export.php` is added)
4. New file can be quickly registered without manual discovery

### The Path Array

The "path array" is a configuration in `/z_us_root.php` that tells UserSpice which folders to monitor:

```php
// Conceptual example from z_us_root.php
$pages_to_monitor = [
    $us_url_root . 'app/cars/',
    $us_url_root . 'app/owners/',
    $us_url_root . 'app/admin/',
];
```

Only paths in this array appear in Page Manager's folder monitoring feature. If developers add a new folder (`app/billing/`), the path array must be updated first for monitoring to work.

## Common Page Patterns

### Admin-Only Page Pattern

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Entire page restricted to admin (permission level 2)
if (!securePage($php_self)) {
    die();
}

// All code here is admin-only
$allUsers = $db->query("SELECT * FROM users")->results();
?>

<!-- Display sensitive data -->
<h1>User Management</h1>
<!-- ... -->
```

**Dashboard registration**:

- Access Level: Private
- Permission Level: 2

### Public Page Pattern

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// No securePage check - page is public
$cars = $db->query("SELECT * FROM cars")->results();
?>

<!-- Display public data -->
<h1>Car Catalog</h1>
<!-- ... -->
```

**Dashboard registration**:

- Access Level: Public
- Permission Level: (not applicable)

### Mixed Access Pattern (Features Based on Permission)

```php
<?php
require_once '../../users/init.php';
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// Page accessible to logged-in users
if (!securePage($php_self)) {
    die();
}

// Get user's cars
$cars = $db->query(
    "SELECT * FROM cars WHERE owner_id = ?",
    [(int)$user->data()->id]
)->results();
?>

<h1>My Cars</h1>
<!-- ... display user's cars -->

<?php if (hasPerm([2])): ?>
    <!-- Admin-only link -->
    <a href="admin-stats.php">View Registry Statistics</a>
<?php endif; ?>
```

**Dashboard registration**:

- Access Level: Private
- Permission Level: 0

## Best Practices

### DO

✅ **Register all administrative pages** as private with appropriate permission levels
✅ **Use descriptive display names** that clearly identify page purpose
✅ **Implement language keys** for all user-facing pages
✅ **Keep the path array updated** when adding new monitoring folders
✅ **Use consistent naming** for language keys (page_section_action format)
✅ **Call securePage()** at the top of private pages to enforce access control
✅ **Document permission requirements** when creating new pages

### DON'T

❌ **Don't register error pages** as private (they need to be accessible to blocked users)
❌ **Don't forget securePage()** checks in private page code
❌ **Don't use hardcoded permission levels** in code (check the page's registered level instead)
❌ **Don't register pages without understanding** whether they should be public or private
❌ **Don't leave language keys empty** if you're implementing internationalization
❌ **Don't add monitoring folders** without updating the path array first

## Integration with Elan Registry Workflow

### New Feature Development

When developers add a new feature:

1. **Create pages** in appropriate folders (e.g., `app/cars/`)
2. **Use securePage()** for access-controlled pages
3. **Notify administrator** to register pages in Page Manager
4. **Administrator registers** with correct access levels and permission requirements
5. **System enforces access control** automatically

### Permission Changes

If you need to change who can access a feature:

1. **Identify the pages** that need new permissions
2. **Update dashboard** to change permission levels
3. **No code changes needed** - system immediately enforces new permissions
4. **Log reviewed** to audit the change

## Troubleshooting

### "Access Denied" Message

If users see access denied:

1. Check the page's registration in Page Manager
2. Verify user's permission level is >= page's required level
3. Confirm the page has `securePage()` check in code
4. Review system logs to see what permission was checked

### Page Not Appearing in Monitoring

If a new page doesn't appear in folder monitoring:

1. Verify folder path is in Page Manager's path array
2. Check that `/z_us_root.php` includes the folder in `$pages_to_monitor`
3. Ensure file is a valid PHP file (`.php` extension)
4. Try refreshing Page Manager or restarting the admin session

### Permission Level Confusion

If unsure what permission level to use:

- **1** = User — any authenticated member (car owners)
- **2** = Administrator
- **3** = Editor

There is no "Moderator" role. `isRegistryAdmin()` is `hasPerm([2, 3])`, so
levels 2 and 3 are the two privileged roles and are treated as equivalent
almost everywhere; admin-only code uses UserSpice's `isAdmin()`, which matches
level 2 exclusively. See
[UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control#permission-levels)
for the authoritative table.

Check your application's permission scheme in settings.

---

**Last Updated**: 2026-02-03
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [UserSpice Admin Dashboard](UserSpice-Admin-Dashboard) | **Home**: [Home](Home) | **Next**: [Database-Driven-Menus](Database-Driven-Menus)
