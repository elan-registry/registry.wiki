# Elan Registry Architecture and Database Design

This page explains the overall structure of the Elan Registry application and how data flows through the system.

## Application Structure

Elan Registry is a car registry application built on top of UserSpice. It's organized into logical directories:

```
/elan_registry/
├── /users/                  ← UserSpice core (NEVER edit)
├── /usersc/                 ← Custom app code (SAFE to edit)
│   ├── /classes/           ← Domain classes (Car, ElanRegistryOwner, etc)
│   ├── /includes/          ← Helper functions and overrides
│   ├── /templates/         ← Site templates and branding
│   └── /plugins/           ← Optional plugins
├── /app/                    ← Application pages (your code)
│   ├── /cars/              ← Car management pages
│   ├── /admin/             ← Admin pages
│   ├── /reports/           ← Analytics and reporting
│   ├── /contact/           ← Contact functionality
│   └── /actions/           ← API endpoints
├── /userimages/            ← User-uploaded car images by car ID
├── /docs/                  ← Documentation system
├── /tests/                 ← Test files
├── z_us_root.php           ← Path configuration file
└── .env.encrypted          ← Encrypted environment variables
```

### Why This Organization?

**The Core `/users/` Directory (UserSpice Framework)**

The `/users/` directory contains the complete UserSpice framework—the authentication, user management, and security infrastructure. This is the "vendor code" you install when you add UserSpice to your project.

**Rule: Never edit files in `/users/`**
- Editing UserSpice core breaks compatibility with updates
- When UserSpice updates, it upgrades the `/users/` directory
- Your custom code would be lost or cause merge conflicts

**Exception:**
- init.php has been modified from the UserSpice installation to load SecureEnvPHP

**The `/usersc/` Directory (Users Custom)**

The `/usersc/` directory is your "safe zone" for customizations. UserSpice deliberately protects this directory—it will never overwrite files you put here, even during framework updates.

**How `/usersc/` Works**:

1. **Same-name files OVERRIDE UserSpice files**
   - File exists in both `/users/` and `/usersc/` with same name
   - UserSpice loads your `/usersc/` version instead
   - Example: Both `/users/classes/User.php` and `/usersc/classes/User.php` exist
   - UserSpice uses the `/usersc/` version (extended User class)

2. **Different names EXTEND UserSpice**
   - New files only in `/usersc/`
   - Add new functionality without modifying UserSpice
   - Example: `/usersc/classes/Car.php` (custom domain class)
   - Example: `/usersc/includes/custom_functions.php` (custom helpers)

**Typical `/usersc/` Contents**:
- **`/classes/`** - Your custom domain classes (Car, ElanRegistryOwner) + overrides
- **`/includes/`** - Custom helper functions, overrides, or server globals
- **`/templates/`** - Your application's HTML/CSS templates (overrides default UserSpice templates)
- **`/plugins/`** - Custom plugins that extend functionality

**Example: Extending the User Class**

UserSpice provides `/users/classes/User.php`. Elan Registry extends it by creating `/usersc/classes/User.php` with additional methods. UserSpice automatically loads the `/usersc/` version instead.

**The `/app/` Directory (Application Pages)**

This is where YOUR application code lives—the pages, API endpoints, and features specific to Elan Registry. This is completely separate from UserSpice framework code.

**The `z_us_root.php` File (Path Configuration)**

This file (described in detail below) tells UserSpice where all the PHP directories are, so it can:
- Load classes correctly regardless of where the request came from
- Monitor file access for security
- Validate that requests come from registered pages

**This separation is key to the UserSpice philosophy**: "unobtrusive" means it doesn't dictate your folder structure. You control where your code goes (`/app/`, `/usersc/`, etc), while UserSpice stays contained in `/users/` and easily updates.

## Database Architecture

### Core Tables

Elan Registry uses these main tables:

| Table | Purpose |
|-------|---------|
| `users` | User accounts (from UserSpice) |
| `profiles` | Extended user data (location, website, bio) |
| `cars` | Vehicle registry records |
| `cars_hist` | Car audit trail (INSERT/UPDATE/DELETE tracked) |
| `car_user` | Car ownership relationships |
| `car_user_hist` | Ownership audit trail |
| `car_transfer_requests` | Pending ownership transfers |
| `elan_factory_info` | Lotus factory specifications |
| `us_menus` | Navigation menus |
| `us_menu_items` | Menu items |
| `audit` | Security audit log |
| `us_settings` | Application configuration |

### Key Relationships

```
users (authentication)
├─ profiles (extended user data)
└─ cars (owned vehicles)
    ├─ cars_hist (audit trail)
    └─ car_transfer_requests (transfer workflow)
```

### Data Denormalization Pattern

The `cars` table includes **cached owner data** for performance:

```sql
cars table:
id              INT
chassis         VARCHAR      -- Vehicle identifier
model_name      VARCHAR      -- Model
owner_id        INT          -- FK to users.id (LOOKUP)
owner_name      VARCHAR      -- Cached: user fname
owner_location  VARCHAR      -- Cached: profile city
-- ... other car fields
```

**Why?** Common queries often need both car data and owner data. Denormalization avoids expensive JOINs:

```php
// Fast: No JOIN needed, owner_location already in cars table
SELECT id, chassis, owner_location FROM cars LIMIT 10;

// vs

// Slower: Requires JOIN to profiles
SELECT c.id, c.chassis, p.city FROM cars c
JOIN users u ON c.owner_id = u.id
LEFT JOIN profiles p ON u.id = p.user_id
LIMIT 10;
```

### Automatic Synchronization with Triggers

Database triggers automatically keep denormalized data in sync:

```sql
-- When a user is updated
CREATE TRIGGER sync_user_to_cars
AFTER UPDATE ON users
FOR EACH ROW
  UPDATE cars SET owner_name = NEW.fname
  WHERE owner_id = NEW.id;

-- When a profile is updated
CREATE TRIGGER sync_profile_to_cars
AFTER UPDATE ON profiles
FOR EACH ROW
  UPDATE cars
  SET owner_location = NEW.city
  WHERE owner_id = NEW.user_id;
```

**Key Rule**: Never manually update `owner_name` or `owner_location` in the cars table. Always update the source (users or profiles table), and triggers will sync it automatically.

## Class Architecture

### Domain Classes Pattern

Elan Registry uses domain classes to encapsulate business logic. All classes follow the same pattern:

**Location**: `/usersc/classes/`

**Example Classes**:
- `Car.php` - Vehicle record operations
- `ElanRegistryOwner.php` - Car registry participant operations
- Exception classes in `/Exceptions/` subfolder

### Class Pattern Structure

```php
class Car {
    private $_db;      // Database connection
    private $_data;    // Current object data

    public function __construct(?int $id = null) {
        $this->_db = DB::getInstance();  // Get database singleton
        if ($id) {
            $this->find($id);  // Load by ID if provided
        }
    }

    public function find(int $id): self {
        // Load object from database
    }

    public function data(): ?object {
        // Return current object data
    }

    public function exists(): bool {
        // Check if object exists
    }

    public function create(array $fields): bool {
        // Create new record
    }

    public function update(array $fields): bool {
        // Update existing record
    }
}
```

### Using Domain Classes

```php
// Create car object and load data
$car = new Car($carId);
$carData = $car->data();

echo $carData->chassis;      // Access properties
echo $carData->model_name;

// Check if exists
if ($car->exists()) {
    // Do something
}

// Update car
$car->update(['body_color' => 'Blue']);
```

### Exception Handling

Custom exceptions are thrown for error conditions:

```php
try {
    $car = new Car(99999);  // Invalid ID
    if (!$car->exists()) {
        throw new CarNotFoundException('Car ID not found');
    }
} catch (CarNotFoundException $e) {
    ApiResponse::notFound('Car not found')->send();
}
```

**Exception classes**: Namespace `ElanRegistry\Exceptions`, stored in `/usersc/classes/Exceptions/`

## Initialization Sequence

Every page goes through this sequence:

### Phase 1: UserSpice Initialization

```php
// /app/cars/details.php
require_once '../../users/init.php';
```

What `init.php` does:
1. Configures secure session cookies
2. Starts PHP session
3. Finds application root (z_us_root.php)
4. Loads class autoloaders
5. Loads environment variables
6. Connects to database
7. Initializes `$user` object
8. Loads `$settings` from database
9. Initializes security headers

**Available after init.php**:
```php
$db          // Database singleton
$user        // Current user (UserSpice User object)
$settings    // Application settings array
$abs_us_root // Absolute filesystem path
$us_url_root // Relative URL path
$php_self    // Current script path
```

### Phase 2: Template Initialization

```php
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';
```

What template prep does:
1. Initializes template system
2. Loads navigation menu
3. Prepares page metadata
4. Sets up error message displays

### Phase 3: Security Check

```php
if (!securePage($php_self)) {
    die();
}
```

What `securePage()` does:
1. Checks if user is logged in
2. Checks if page is registered in UserSpice
3. Checks if user has required permission
4. Logs denied attempts to audit table

**Must be called immediately after template prep**, before any page logic.

### Phase 4: Your Application Code

```php
// Get input safely
$carId = (int) Input::get('id');

// Load domain object
$car = new Car($carId);
$carData = $car->data();

// Check permission
if (!hasPerm([2]) && $car->data()->owner_id !== (int)$user->data()->id) {
    ApiResponse::forbidden('You cannot edit this car')->send();
}

// Process form
if ($method === 'POST') {
    Token::check('edit_car');  // CSRF check
    $car->update(['body_color' => Input::sanitize('body_color')]);
    logger((int)$user->data()->id, LogCategories::LOG_CATEGORY_CAR_EDIT, "Updated car");
}
```

## Transfer Workflow

Ownership transfer is a multi-step workflow:

### Step 1: Request Initiation

A new owner submits a transfer request:
- Request stored in `car_transfer_requests` table
- Unique security token generated
- Status set to "pending"
- Current owner is notified

```
New Owner
    ↓
Submits Transfer Request
    ↓
System Creates Token
    ↓
Stores in car_transfer_requests
    ↓
Current Owner Notified
```

### Step 2: Current Owner Review

Current owner can approve or deny:
- Receives notification with link
- Reviews request details
- Approves or denies with optional reason
- Response is recorded with timestamp

### Step 3: Admin Overview (Optional)

Administrators can review pending transfers:
- View all pending transfer requests
- Add administrative notes
- Manually approve or deny
- Mark as completed

### Step 4: Completion

On approval:
1. Car ownership transferred to new owner
2. Car data updated with submitted information
3. Request status changed to "completed"
4. All changes logged to audit trails
5. Historical records created

```
Approval
    ↓
Transfer Car Ownership
    ↓
Update Car Data
    ↓
Update car_transfer_requests Status
    ↓
Create Historical Records
    ↓
Log to Audit Trail
```

### Transfer Request Data

The `car_transfer_requests` table stores:

| Field | Purpose |
|-------|---------|
| `id` | Request identifier |
| `status` | pending, completed, denied |
| `requesting_user_id` | User requesting transfer |
| `car_id` | Car being transferred |
| `security_token` | Unique validation token |
| `token_expires_at` | Token expiration time |
| `submitted_data` | JSON snapshot of car data |
| `admin_notes` | Optional admin comments |
| `denial_reason` | Why it was denied |
| `timestamps` | created_at, updated_at, approved_at, denied_at |

### Transfer Status Values

The `status` field in `car_transfer_requests` has three valid values:

| Status | Meaning | Can Transition To | Notes |
| ---- | ---- | ---- | ---- |
| `pending` | Awaiting current owner approval | completed, denied | Initial state when request created |
| `completed` | Transfer approved and executed | (none) | Final state - car ownership transferred |
| `denied` | Transfer rejected by owner or admin | (none) | Final state - owner declined transfer |

A transfer request cannot move backward (e.g., from completed back to pending). Once in a final state (completed or denied), it remains unchanged in the database for audit purposes.

## Terminology: Users vs Owners

This is critical for understanding the codebase:

### Users = Authentication Context

**What it is**: An account in the UserSpice authentication system

**Where**: `users` table, `$user` global variable

**Used for**: Login, sessions, permissions

```php
if ($user->isLoggedIn()) {
    $userId = (int)$user->data()->id;
}
```

### Owners = Business Domain

**What it is**: A car registry participant (may or may not be a User)

**Where**: Business logic, UI labels, car ownership context

**Used for**: Car registry operations, "who owns this car?"

```php
$owner = getUserWithProfile($carData->owner_id);
echo "Car owned by {$owner->fname}";
```

### How to Use Correctly

```php
// ✅ CORRECT: UserSpice context uses "user" terminology
$user = new User();  // UserSpice class
if ($user->isLoggedIn()) { }

// ✅ CORRECT: Business logic uses "owner" terminology
$owner = new ElanRegistryOwner($userId);
$ownerData = $owner->data();

// ✅ CORRECT: Database queries use table names
$result = $db->query("SELECT * FROM users WHERE id = ?", [$userId]);

// ✅ CORRECT: UI labels use "owner"
echo "<h3>Car Owner Information</h3>";
echo "<button>Contact Owner</button>";
```

## Path Management (z_us_root.php)

UserSpice needs to know what directories contain PHP files for security purposes.

**File**: `/z_us_root.php`

**What it does**:
1. Finds application root (by looking for `composer.json`)
2. Calculates filesystem path and URL path
3. Makes available as `$abs_us_root` and `$us_url_root`

**Contains list of all directories with PHP files**:
```php
$path = [
    '',
    'users/',
    'usersc/',
    'app/',
    'app/cars/',
    'app/admin/',
    'app/reports/',
    'app/reports/api/',
    // ... more directories
];
```

**Important**: When you add a new directory with PHP files, **you must add it to the `$path` array**. This ensures:
- Proper path resolution
- Security monitoring
- File access logging

## Logging and Audit Trail

All significant actions are logged:

### Action Logging

```php
logger(
    (int)$user->data()->id,
    LogCategories::LOG_CATEGORY_CAR_EDIT,
    "Updated car $carId: changed color to Blue"
);
```

**Log Categories**: Defined in `LogCategories.php`
- LOGIN, LOGOUT
- CAR_CREATE, CAR_EDIT, CAR_DELETE
- TRANSFER_REQUEST, TRANSFER_APPROVE, TRANSFER_DENY
- ERROR
- (and others)

### Denied Access Logging

When `securePage()` denies access, it automatically logs:
- User ID
- Timestamp
- Page attempted
- IP address

Viewable in UserSpice Admin → Audit Log

## Performance Considerations

### Caching Strategy

Denormalized owner data in cars table improves performance:
- Avoid JOINs to profiles for common queries
- Automatic synchronization with database triggers
- Trade small storage cost for query speed

### Database Indexes

Key indexes exist on:
- `users.id` (primary key)
- `users.email` (unique login)
- `cars.owner_id` (ownership lookups)
- `car_transfer_requests.car_id` (transfer workflow)
- `car_transfer_requests.status` (finding pending)

## Configuration

### Environment Variables (.env)

```
DATABASE_DRIVER=mysql
DATABASE_HOST=localhost
DATABASE_NAME=elan_registry
DATABASE_USER=app_user
DATABASE_PASS=secure_password
```

**Loaded by**: `users/init.php`

**Access**: Use `getenv('DATABASE_HOST')` or config object

### Database Settings (us_settings table)

```
session_timeout: 1440 (minutes)
email_verification_required: 1
site_name: "Lotus Elan Registry"
elan_google_geo_key: "..." (API key for geocoding)
```

### Admin Configuration

UserSpice Admin panel (`/users/admin/`) allows configuration of:
- User accounts
- Permission levels
- Page registration
- Menu management
- Settings

## Key Files Reference

| File | Purpose |
|------|---------|
| `z_us_root.php` | Path resolution and directory registry |
| `users/init.php` | UserSpice initialization |
| `usersc/classes/Car.php` | Car domain class |
| `usersc/classes/ElanRegistryOwner.php` | Owner domain class |
| `usersc/includes/custom_functions.php` | Helper functions (getUserWithProfile, etc) |
| `usersc/includes/server_globals.php` | Validated server variables |
| `usersc/includes/security_headers.php` | Security headers |
| `usersc/templates/ElanRegistry/` | Site templates |
| `/app/cars/` | Car management pages |
| `/app/admin/` | Admin interface |
| `/app/reports/` | Analytics and reporting |

## Architecture Principles

### 1. Separation of Concerns

- UserSpice handles authentication and security
- Domain classes handle business logic
- Pages handle user interaction
- Templates handle presentation

### 2. Defense in Depth

Multiple overlapping security layers:
- Authentication (login)
- Authorization (permissions)
- CSRF protection (tokens)
- Input validation (sanitization)
- Audit logging (tracking)

### 3. Safe Defaults

- Never update denormalized data directly (use triggers)
- Always use prepared statements
- Always validate user input
- Always check permissions
- Always log significant actions

## Next Steps

Now that you understand the architecture:

- **To see integration patterns**: Read [Customization and Integration Patterns](Customization-and-Integration-Patterns)
- **To understand page structure**: Read [Understanding the Page Framework](Understanding-the-Page-Framework)
- **For security details**: Read [Page Security and Access Control](Page-Security-and-Access-Control)

---

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed

**Previous**: [UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts) | **Home**: [Home](Home) | **Next**: [Registry Installation](Registry-Installation)
