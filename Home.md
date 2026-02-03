# UserSpice Integration Overview

This wiki provides comprehensive documentation on how the Elan Registry application uses the UserSpice authentication framework.

## What This Wiki Is For

This wiki is designed to help **developers** understand:

- How UserSpice is integrated into the Elan Registry codebase
- Core UserSpice concepts and Elan Registry patterns
- How pages initialize, authenticate, and authorize access
- How user data flows through the system
- How to safely customize and extend UserSpice

## Target Audience

- **Developers onboarding** to the Elan Registry codebase
- **Developers** who need to understand UserSpice integration patterns
- **Developers** who want to learn the architecture

**Not for**: AI assistants (see [USERSPICE_FUNCTIONS.md](../docs/development/USERSPICE_FUNCTIONS.md) for function signatures)

## How This Wiki Differs From Repository Documentation

| Document | Best For | Use When |
| ---- | ---- | ---- |
| **GitHub Wiki** | Conceptual learning | Learning "why" and understanding integration |
| **USERSPICE_FUNCTIONS.md** | Function reference | Looking up function signatures or parameters |
| **INTEGRATION.md** | Code patterns | Implementing features using UserSpice |
| **PAGE_LOADING_FLOW.md** | Debugging | Troubleshooting initialization issues |
| **ARCHITECTURE.md** | System design | Understanding overall system design |

## Recommended Reading Order

1. **[Home](Home)** (you are here) - Overview and orientation
2. **[UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)** - What UserSpice provides (authentication, permissions, CSRF, etc)
3. **[Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)** - Application structure, database schema, and transfer workflow
4. **[Understanding the Page Framework](Understanding-the-Page-Framework)** - How pages initialize and load
5. **[Page Security and Access Control](Page-Security-and-Access-Control)** - Permissions and authentication in practice
6. **[Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept)** - Data management and terminology
7. **[Customization and Integration Patterns](Customization-and-Integration-Patterns)** - Safe customization and code patterns
8. **[Navigation and Menus](Navigation-and-Menus)** - Menu system
9. **[Plugins and Customization](Plugins-and-Customization)** - Extending UserSpice

## What Is UserSpice?

[UserSpice](https://userspice.com/) is a lightweight PHP authentication and user management framework with these core features:

### Philosophy: "Unobtrusive, feature-rich without bloat"

- Single line of code for page protection: `securePage($php_self)`
- Non-hierarchical permission system (permissions are independent, not levels)
- Database-driven menus and page management
- Built-in CSRF protection and input validation
- No bloat—use only what you need

### Official Documentation

For UserSpice concepts explained from first principles, see the [UserSpice Knowledge Base](https://userspice.com/kb/).

## Directory Structure

```text
/elan_registry/
├── /users/                  ← UserSpice core (never edit)
├── /usersc/                 ← Custom app code (safe to edit)
│   ├── /classes/           ← Custom classes (Car, ElanRegistryOwner, etc)
│   ├── /includes/          ← Custom helpers and overrides
│   └── /templates/         ← Template system
├── /app/                    ← Application pages
├── z_us_root.php           ← Path configuration
└── users/init.php          ← Initialization entry point
```

### Key Files

| File | Purpose |
| ---- | ------- |
| `z_us_root.php` | Path resolution (update when adding directories) |
| `users/init.php` | UserSpice initialization (include in every page) |
| `usersc/classes/ElanRegistryOwner.php` | User wrapper pattern for business logic |
| `usersc/includes/custom_functions.php` | Custom helpers (getUserWithProfile, isRegistryAdmin) |
| `usersc/includes/server_globals.php` | Validated server variables (use instead of $_SERVER) |

## How Elan Registry Uses UserSpice

### Authentication & Sessions

- UserSpice handles login/logout and session management
- All pages check authentication via `securePage($php_self)`
- Master account (user_id = 1) has admin overrides

### Page Security & Access Control

- Pages must be registered in UserSpice admin panel
- Access controlled by non-hierarchical permission levels (1=User, 2=Admin, 3=Editor)
- Inline permission checks via `hasPerm()` function

### User & Profile Management

- UserSpice `User` class handles authentication data
- Custom `users.profiles` table stores additional owner information
- `ElanRegistryOwner` wrapper class adds business logic on top

### Navigation & Menus

- Database-driven menus (us_menus, us_menu_items tables)
- Menu class filters items by user permissions
- Configured in UserSpice admin panel

### Data Validation & Security

- Input validation via `Input::get()` and `Input::sanitize()`
- Prepared statements for all database queries via `DB::getInstance()` class
- CSRF protection via `Token::generate()` and `Token::check()`

### Customization

- `/usersc/` directory for safe customizations (survives UserSpice updates)
- Plugin system for extending functionality
- Template system for site branding
- Custom loader for initialization hooks

## Key Concepts to Understand

### Sessions & CSRF Protection

- UserSpice creates secure, signed sessions
- All forms must include CSRF tokens from `Token::generate()`
- Session timeout configured in database settings
- AJAX requests must validate CSRF tokens

### Non-Hierarchical Permissions

- Permissions are **independent**, not hierarchical levels
- User might have permission for "edit cars" but not "delete cars"
- Each page can require different permission combinations
- Default levels: 1 (User), 2 (Admin), 3 (Editor)

### Database Operations

- All queries use `DB::getInstance()` (PDO prepared statements)
- Never use direct `mysql_*` functions or raw queries
- Use parameterized queries to prevent SQL injection

### Terminology: Users vs Owners

- **Users**: Authentication context (UserSpice, `users` table, login sessions)
- **Owners**: Car registry business domain (car ownership, profiles, business logic)
- Code uses both terms: `$user` (UserSpice) vs `$owner` (ElanRegistryOwner)

## Essential Files to Review

### To Understand Initialization

- Read `users/init.php` - What runs when pages load
- Read `usersc/includes/server_globals.php` - Validated server variables
- See [Understanding the Page Framework](Understanding-the-Page-Framework)

### To Understand Permissions

- Review a page with `securePage()` call
- Check `users/classes/User.php` for User class
- See [Page Security and Access Control](Page-Security-and-Access-Control)

### To Understand User Data

- Review `usersc/classes/ElanRegistryOwner.php` - Business logic wrapper
- Check `usersc/includes/custom_functions.php` - Helper functions
- See [Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept)

### To Understand Menus

- Review `usersc/templates/ElanRegistry/navigation.php` - Navigation implementation
- Check `users/classes/Menu.php` - Menu rendering class
- See [Navigation and Menus](Navigation-and-Menus)

## Quick Reference

### Authentication Check

```php
if (!$user->isLoggedIn()) {
    // Redirect to login
}
```

### Permission Check

```php
if (!hasPerm([2, 3])) {  // Admin or Editor
    // Denied
}
```

### Get User Data

```php
$userData = getUserWithProfile($userId);  // Preferred
$userId = (int) currentUserId();
```

### Validate Server Variables

```php
if ($is_https) { /* secure */ }
$url = $current_origin . '/path';
logger($userId, LogCategories::LOG_CATEGORY_ACTION, "User action");
```

### Form with CSRF Protection

```php
<form method="POST">
    <?=Token::generate('form_name')?>
    <!-- form fields -->
</form>
```

## Troubleshooting

### "Page not registered" Error

- Page must be registered in UserSpice Admin → Page Management
- Check that `$php_self` path matches registered path exactly

### "Permission denied" on page you should have access to

- Check if user has required permission level
- Verify permission is assigned to page in admin panel
- Check if page requires specific feature-level permissions via `hasPerm()`

### $_SERVER variables aren't working

- Use validated server globals instead (`$host`, `$is_https`, `$current_url`, etc)
- See [Understanding the Page Framework](Understanding-the-Page-Framework) → Server Globals section

### Can't find a function

- Check [USERSPICE_FUNCTIONS.md](../docs/development/USERSPICE_FUNCTIONS.md) for UserSpice functions
- Check `usersc/includes/custom_functions.php` for Elan Registry helpers

## Links to External Documentation

### Official UserSpice KB

- [UserSpice Home](https://userspice.com/)
- [UserSpice Knowledge Base](https://userspice.com/kb/)
- [How Permission Levels Work](https://userspice.com/how-permission-levels-work/)
- [User Management](https://userspice.com/user-management/)
- [Understanding the usersc Folder](https://userspice.com/understanding-the-usersc-folder/)

### Elan Registry Repository Documentation

- [ARCHITECTURE.md](../docs/development/ARCHITECTURE.md) - System architecture
- [INTEGRATION.md](../docs/development/INTEGRATION.md) - Code integration patterns
- [USERSPICE_FUNCTIONS.md](../docs/development/USERSPICE_FUNCTIONS.md) - Function reference
- [CLASSES.md](../docs/development/CLASSES.md) - Custom class documentation
- [DATABASE.md](../docs/development/DATABASE.md) - Database schema
- [PAGE_LOADING_FLOW.md](../docs/development/PAGE_LOADING_FLOW.md) - Initialization sequence
- [CODING_STANDARDS.md](../docs/development/CODING_STANDARDS.md) - Code quality requirements
- [ERROR_HANDLING.md](../docs/development/ERROR_HANDLING.md) - Error handling patterns

## Getting Help

- **For function signatures**: See [USERSPICE_FUNCTIONS.md](../docs/development/USERSPICE_FUNCTIONS.md)
- **For code patterns**: See [INTEGRATION.md](../docs/development/INTEGRATION.md)
- **For UserSpice concepts**: See [UserSpice Knowledge Base](https://userspice.com/kb/)
- **For debugging**: See [PAGE_LOADING_FLOW.md](../docs/development/PAGE_LOADING_FLOW.md)

---

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.13.0 - v2.14.x
**UserSpice Version**: 5.3.x
