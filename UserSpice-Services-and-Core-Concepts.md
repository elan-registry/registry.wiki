# UserSpice Services and Core Concepts

This page explains what UserSpice is and the core services it provides—before looking at how Elan Registry uses those services.

## What is UserSpice?

[UserSpice](https://userspice.com/) is a lightweight PHP authentication and user management framework. Its design philosophy is "unobtrusive, feature-rich without bloat"—meaning it provides powerful features without forcing complexity on you.

Instead of being a heavy framework that dictates your entire application structure, UserSpice handles authentication and user management while staying out of your way. You can build any kind of application on top of it.

## Core Services UserSpice Provides

### 1. Authentication (Login/Logout)

**What it does**: Manages user login and logout, plus session handling.

**How it works**:

- User submits username/password
- UserSpice hashes the password and compares to stored hash
- If match, creates secure session cookie
- UserSpice validates the session on each page request
- Optionally use additional login mechanisms (login by email, passkeys, other identity providers via plugins)

**You interact with it via**:

```php
// Check if logged in
if ($user->isLoggedIn()) {
    $userId = $user->data()->id;
}

// Logout
$user->logout();
```

### 2. Sessions and Remember-Me Cookies

**What it does**: Maintains user sessions across page requests and offers optional "remember me" functionality.

**How it works**:

- UserSpice creates the session cookie with secure flags (HttpOnly, Secure, SameSite)
- UserSpice stores session data on the server
- Optional remember-me cookie for persistent login across browser closes
- Automatic session restoration when remember-me cookie exists

**Configuration**: Configure session timeout and remember-me duration in database settings.

### 3. Permissions (Non-Hierarchical)

**What it does**: Controls which actions each user can take.

### Key concept: Permissions are independent, NOT hierarchical

```text
❌ WRONG (Hierarchical thinking):
User Level 1 can do: view
User Level 2 (Admin) can do: everything + admin stuff

✅ CORRECT (Independent thinking):
Permission Level 1: Can view cars, edit own profile
Permission Level 2: Can manage all cars, manage users
Permission Level 3: Can verify cars, approve transfers
```

Each permission level is independent—you're not inheriting lower permissions.

**You interact with it via**:

```php
// Check if user has specific permission
if (hasPerm([2])) {  // Admin only
    // Show admin features
}
```

### 4. User Management

**What it does**: Create, find, update, and manage user verification.

**Includes**:

- User creation with email verification
- Email validation
- Password hashing and validation
- Finding users by ID, email, or username
- Permission level assignment

**How it works**:
UserSpice maintains user information across two tables:

1. **`users` table** (core authentication data)
   - id, username, email, password (hashed), fname, lname, permissions, verified, last_login, created_at
   - Stores authentication credentials and basic identity info

2. **`profiles` table** (extended user information)
   - user_id (foreign key), and additional fields for extended profile data
   - Keeps authentication data separate from profile customization
   - Allows applications to extend user information without modifying core UserSpice tables

**Configuration**:

UserSpice reads configuration from the admin panel and the database settings table:

1. **Admin Panel/Dashboard** (web interface at `/users/admin/`)
   - User management (create, edit, delete users)
   - Permission levels
   - Page registration
   - Menu management
   - Settings management
   - No coding required

2. **Database Settings Table** (`settings`)
   - Session timeout duration
   - Email verification requirements
   - Password requirements
   - Custom settings
   - UserSpice code can read these settings from the database.

**Elan Registry Extension**:

Elan Registry uses PHP constants and `.env` values for project configuration.
The UserSpice `settings` table holds UserSpice settings. See [File Storage and
Image Handling](File-Storage-and-Image-Handling) for image and expiry settings.

### 5. CSRF Protection (Cross-Site Request Forgery)

**What it does**: Prevents attackers from tricking users into performing unwanted actions.

**How it works**:

1. Generate a unique, session-specific token for each form.
2. Add the token to the form as a hidden field.
3. When the form submits, UserSpice validates the token against the session.
4. If the tokens do not match, UserSpice rejects the request.

**You interact with it via**:

```php
// Generate token in form
<?=Token::generate()?>

// Validate token before processing
Token::check(Input::get('csrf'));
```

### 6. Input Validation and Sanitization

**What it does**: Safely retrieve and validate user input.

**How it works**:

- `Input::get()` retrieves from GET/POST/PUT
- `Input::raw()` returns the value unmodified, for safe storage
- Prevents XSS and SQL injection attacks

**You interact with it via**:

```php
// Get and sanitize in one step
$color = Input::raw('body_color');

// Type casting for integers
$id = (int) Input::get('id');
```

**How These Work Together**:

The lifecycle of safe user input handling:

1. **Type Cast First**: Convert to expected type immediately

   ```php
   $id = (int) Input::get('id');  // Guarantees integer
   ```

2. **Validate Format**: Validate ranges, patterns, and required fields

   ```php
   if ($id < 1) throw new InvalidArgumentException('ID must be positive');
   ```

3. **Use in Queries**: Parameterized statements prevent SQL injection

   ```php
   $result = $db->query("SELECT * FROM cars WHERE id = ?", [$id]);
   ```

4. **Sanitize Output**: Before displaying to users

   ```php
   echo htmlspecialchars($result->model_name);  // Safe HTML output
   ```

This three-layer approach (type, validate, parameterize, sanitize) provides defense in depth against common web vulnerabilities.

### 7. Database Operations (Prepared Statements)

**What it does**: Provides safe database queries with automatic SQL injection prevention.

**How it works**:

- Uses PDO prepared statements under the hood
- Values are automatically escaped
- You pass data separately from SQL structure
- Prevents SQL injection attacks

**You interact with it via**:

```php
// Safe database query with parameterized values
$result = $db->query(
    "SELECT * FROM cars WHERE id = ? AND owner_id = ?",
    [$carId, $userId]
);
```

### 8. Page Registration and Security

**What it does**: Registers pages in the system and controls access at the page level.

**How it works**:

- Administrators must register pages in UserSpice
- Each page can require specific permission levels
- `securePage()` determines whether UserSpice authenticated the user and whether the user has permission to access the page
- UserSpice logs failed access attempts in the audit trail

**You interact with it via**:

```php
// Protect a page - checks login + permission
if (!securePage($php_self)) {
    die();  // Stop execution if denied
}
```

### 9. Database-Driven Menus

**What it does**: Manages navigation menus through the database instead of hard-coding them.

**How it works**:

- The `us_menus` table stores menus
- The `us_menu_items` table stores menu items
- Each item can have permission restrictions
- The Menu class filters items based on user permissions

**You interact with it via**:

```php
// Display a menu
$menu = new Menu('Main Navigation');
$menu->display();  // Shows only items user has permission for
```

### 10. Audit Logging

**What it does**: Records who did what, when, and from where.

**Includes**:

- Login/logout events
- Denied access attempts
- User actions (custom logging)
- IP address tracking
- Timestamp recording

**You interact with it via**:

```php
logger($userId, LogCategories::LOG_CATEGORY_ACTION, "User did something");
```

## UserSpice Architecture Simplified

```text
User Request
    ↓
users/init.php (UserSpice initialization)
    ├─ Start session
    ├─ Connect to database
    ├─ Load current user
    ├─ Load settings
    └─ Initialize security
    ↓
Your Page Code
    ├─ Check securePage() (authentication + permission)
    ├─ Retrieve user input with Input::get/sanitize()
    ├─ Query database with DB::query() (safe)
    ├─ Check permissions with hasPerm()
    ├─ Use Token::generate/check() for forms
    └─ Call logger() for audit trail
    ↓
Response to User
```

## UserSpice Configuration

Configure UserSpice through these sources:

1. **Database Settings Table** (`settings`)
   - Session timeout duration
   - Email verification requirements
   - Password requirements
   - Custom settings

2. **Admin Panel** (UserSpice web interface)
   - User management
   - Permission levels
   - Page registration
   - Menu management
   - Settings

3. **Environment Variables** (`.env` file)
   - Database credentials

## Key Files in UserSpice

| File | Purpose |
| ------ | --------- |
| `users/init.php` | Entry point - initializes everything |
| `users/classes/User.php` | User object with authentication methods |
| `users/classes/DB.php` | Database singleton for safe queries |
| `users/classes/Token.php` | CSRF token generation and validation |
| `users/classes/Input.php` | Safe input retrieval and sanitization |
| `users/classes/Menu.php` | Database-driven menu rendering |
| `users/helpers/helpers.php` | Helper functions (securePage, hasPerm, etc) |

## Security Philosophy

UserSpice uses **defense in depth**:

1. **Authentication**: Is the user who they claim to be? (login)
2. **Authorization**: Does the user have permission? (permission check)
3. **CSRF Protection**: Is this request legitimate? (token validation)
4. **Input Validation**: Is the data safe? (sanitization)
5. **Audit Logging**: Can we track what happened? (logging)

Each layer is independent—if one fails, others catch the problem.

## Next Steps

Now that you understand UserSpice's core services:

- **To see how pages initialize**: Read [Understanding the Page Framework](Understanding-the-Page-Framework)
- **To understand permissions in detail**: Read [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control)
- **To see how Elan Registry builds on UserSpice**: Read [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)

---

**Last Updated**: 2026-02-02
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed
**Official Documentation**: [UserSpice Knowledge Base](https://userspice.com/kb/)

**Previous**: [Home](Home) | **Home**: [Home](Home) | **Next**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)
