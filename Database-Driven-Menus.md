# Database-Driven Menus (Classic Navigation)

The Classic Menu system (also called "Database-Driven Menus") is UserSpice's legacy navigation system that stores menu items in the database rather than hardcoding them. This approach allows administrators to modify navigation without touching code.

## What Is Classic Menu?

Classic Menu is a database table where navigation items are stored. Each row represents a menu item with properties like:

- Display label
- Link/URL
- Visibility (logged in or not)
- Parent relationship (for hierarchical menus)
- Display order
- Icon styling
- Permission restrictions

**Key principle**: Navigation is data-driven. Change the database, change the menus on your site instantly.

### Classic Menu Admin Interface

The Classic Menu admin shows all menu items in a database table with columns for Label, Parent, Link, Logged In status, Display Order, and Icon:

<img width="1623" height="792" alt="Screenshot 2026-02-03 at 8 30 04 AM" src="https://github.com/user-attachments/assets/5231c0fa-aeca-4d62-8c3a-68e7fa3bce02" />

## Why Classic Menu Matters for Elan Registry

Elan Registry uses Classic Menu to show different navigation to different audiences:

- **Anonymous visitors** see a catalog-browsing menu
- **Logged-in owners** see their car management menu plus catalog
- **Administrators** see extra admin features

All controlled through the database without code changes.

## The Two-Entry Pattern: Critical Concept

The most important thing to understand about Classic Menu is that **menu items often appear twice** in the database.

### Why Two Entries?

A single navigation item might need to behave differently depending on whether the user is logged in:

| Scenario | Logged-In User | Anonymous User |
| ---------- | ---------------- | ---------------- |
| **Same link, different label** | "My Cars" (shows their cars) | "Browse Cars" (shows all) |
| **Different links entirely** | Link to `/account/profile.php` | Link to `/users/login.php` |
| **Different visibility** | "Delete Car" (dangerous operation) | Hidden entirely |

To handle this, the same menu item appears **twice** with different "Logged In" settings.

### Real Elan Registry Example

The **Home** link appears in the database twice:

| ID | Label | Link | Logged In | Display Order |
| ---- | ------- | ------ | ----------- | ---------------- |
| 17 | Home | / | No | 0 |
| 38 | Home | /dashboard.php | Yes | 0 |

**What happens**:

- Anonymous visitors see: Home → `/` (general homepage)
- Logged-in owners see: Home → `/dashboard.php` (personalized dashboard)

Both entries have the same label, but different links and audience.

### Another Example: Car Listing

| ID | Label | Link | Logged In | Display Order |
| ---- | ------- | ------ | ----------- | ---------------- |
| 25 | List Cars | /cars/catalog.php | No | 10 |
| 39 | List Cars | /dashboard/my-cars.php | Yes | 10 |

**What happens**:

- Anonymous visitors see: "List Cars" → public catalog
- Logged-in owners see: "List Cars" → their personal car list

Same label, different target audiences and links.

## Menu Database Structure

### Key Fields Explained

| Field | Purpose | Example Values |
| ------- | --------- | ----------------- |
| **ID** | Unique identifier | 1, 17, 25, 38, 39 |
| **Label** | Display text in menu | "Home", "My Cars", "Car Details" |
| **Link** | Page/URL to navigate to | "/", "/cars/details.php?id=123" |
| **Logged In** | Visibility filter | Yes / No |
| **Parent** | Parent menu item (for hierarchy) | 0 (top-level), or parent ID |
| **Display Order** | Sort position in menu | 0, 10, 20, 30, 40, 50 |
| **Icon Class** | CSS class for icon | "fa fa-car", "fa fa-home" |
| **Authorized Groups** | Restrict by permission | Admin only, Moderators, etc. |

### Understanding Display Order

Display order controls the sequence items appear in menus. The system uses **increments of 10** rather than sequential 1, 2, 3:

```text
Display Order: 0     ← First item
Display Order: 10    ← Second item
Display Order: 20    ← Third item
Display Order: 30    ← Fourth item
Display Order: 40    ← Fifth item
Display Order: 50    ← Sixth item
```

**Why increments of 10?** This allows easy insertion of new items without reordering existing ones. If you need to insert something between "10" and "20", use "15":

```text
Order 0:     Home
Order 10:    Browse Cars
Order 15:    ← New item inserted here
Order 20:    About
Order 30:    Contact
```

### Hierarchy: Parent and Child Items

Menu items can be nested using parent-child relationships:

| ID | Label | Parent | Display Order |
| ---- | ------- | -------- | ---------------- |
| 1 | Account | 0 | 40 |
| 2 | Profile | 1 | 10 |
| 3 | Settings | 1 | 20 |
| 4 | Logout | 1 | 30 |

**Structure**:

```text
Account (ID 1)
├── Profile (ID 2, parent=1)
├── Settings (ID 3, parent=1)
└── Logout (ID 4, parent=1)
```

All child items have `Parent = 1` (the Account menu's ID). Display order applies within each menu level (parents have their own sequence, children have their own).

### Icons: Font Awesome Integration

The **Icon Class** field stores Font Awesome CSS classes:

| Icon Class | Displays |
| ------------ | ---------- |
| `fa fa-home` | House icon |
| `fa fa-car` | Car icon |
| `fa fa-users` | Users icon |
| `fa fa-cogs` | Settings gear icon |
| `fa fa-sign-out` | Logout arrow icon |

The system outputs these in HTML like:

```html
<a href="/cars"><i class="fa fa-car"></i> My Cars</a>
```

Leaving Icon Class empty displays text-only menu items.

### Authorized Groups: Permission Restrictions

The **Authorized Groups** field restricts menu visibility based on user permissions:

| Setting | Effect |
| --------- | -------- |
| (empty) | All users see this item |
| "2" | Only permission level 2 (admin) |
| "1" | Only permission level 1+ |
| "1,2" | Permission level 1 or 2 only |

Examples:

- Admin-only menu: "Delete All Cars" with Authorized Groups = "2"
- Owner-only menu: "My Cars" with Authorized Groups = "1,2" (owners and admins)
- Public menu: "Browse Cars" with Authorized Groups = (empty)

## Creating Menu Items: The Pattern

When adding a new navigation item that should show to both logged-in and anonymous users, you typically create **two separate entries**:

### Example: Adding a "Contact Us" Menu Item

**For Anonymous Users**:

```text
Label:              Contact Us
Link:               /contact.php
Logged In:          No
Parent:             0
Display Order:      60
Icon Class:         fa fa-envelope
Authorized Groups:  (empty)
```

**For Logged-In Users** (showing at different position with contact tracking):

```text
Label:              Contact Us
Link:               /dashboard/contact.php?tracking=1
Logged In:          Yes
Parent:             0
Display Order:      35
Icon Class:         fa fa-envelope
Authorized Groups:  0
```

**Result**:

- Anonymous visitors see "Contact Us" → `/contact.php` at position 6
- Logged-in users see "Contact Us" → `/dashboard/contact.php?tracking=1` at position 3.5

### Editing a Menu Item

Individual menu items are edited through a form interface showing all configurable properties:

<img width="1638" height="788" alt="Screenshot 2026-02-03 at 8 31 20 AM" src="https://github.com/user-attachments/assets/1a739a4c-f835-41b1-ad68-f5e44d645ec6" />

## Menu Configuration in Elan Registry

### Public Navigation (Logged In = No)

For visitors not logged in:

| Item | Link | Order | Purpose |
| ------ | ------ | ------- | --------- |
| Home | / | 0 | Landing page |
| Browse Cars | /cars/catalog.php | 10 | Public car listing |
| Owners | /owners/directory.php | 20 | Directory of owners |
| About | /about.php | 30 | Project information |
| Contact | /contact.php | 40 | Get in touch |
| Login | /users/login.php | 50 | Sign in |
| Register | /users/register.php | 60 | Create account |

### Authenticated User Navigation (Logged In = Yes)

For logged-in registry members:

| Item | Link | Order | Parent | Purpose |
| ------ | ------ | ------- | -------- | --------- |
| Dashboard | /dashboard.php | 0 | 0 | Main hub |
| My Cars | /dashboard/cars.php | 10 | 0 | Manage owned cars |
| Add Car | /dashboard/cars/add.php | 15 | 0 | Register new car |
| My Account | - | 30 | 0 | Account menu |
| ├─ Profile | /account/profile.php | 10 | (My Account) | User details |
| ├─ Settings | /account/settings.php | 20 | (My Account) | Preferences |
| └─ Logout | /users/logout.php | 30 | (My Account) | Sign out |
| Browse | /cars/catalog.php | 40 | 0 | View all cars |

### Admin Navigation (Logged In = Yes + Authorized Groups = 2)

Only administrators see:

| Item | Link | Order | Authorized | Purpose |
| ------ | ------ | ------- | ------------ | --------- |
| Admin | - | 80 | 2 | Admin menu |
| ├─ Dashboard | /admin/dashboard.php | 10 | 2 | Admin hub |
| ├─ Manage Users | /admin/users.php | 20 | 2 | User administration |
| ├─ Manage Cars | /admin/cars.php | 30 | 2 | Car quality |
| └─ Settings | /admin/settings.php | 40 | 2 | System config |

## Classic Menu vs. UltraMenu

Elan Registry uses the Classic Menu system, but UserSpice also includes a modern alternative called **UltraMenu**. Understanding the difference helps you work with whichever is in use.

### Classic Menu (Current System)

**Characteristics**:

- Database-driven storage
- Hierarchical through parent IDs
- Two-entry pattern for logged-in vs. anonymous
- Simpler to understand conceptually
- Good for small to medium menus

**Best for**:

- Small to medium applications
- Simple hierarchies
- Multiple audiences (logged-in vs. not)

**Where to configure**: UserSpice Admin > Menus (or similar)

### UltraMenu (Modern Alternative)

**Characteristics**:

- More advanced features
- Role-based visibility
- Template system for custom rendering
- More powerful permission system
- Better for complex applications

**Best for**:

- Large applications with complex menus
- Custom menu rendering
- Advanced permission schemes

**Note**: If migrating to UltraMenu in the future, Classic Menu configuration would transfer but with some restructuring needed.

## Adding and Managing Menu Items

### Adding a New Menu Item

In the UserSpice Admin Dashboard, typically:

1. Click "Add Menu Item"
2. Fill in the fields:
   - **Label**: What users see
   - **Link**: Where it goes
   - **Parent**: 0 for top-level, or parent item ID for nested
   - **Display Order**: Use increments of 10
   - **Logged In**: Yes or No (or create two entries)
   - **Icon Class**: Font Awesome icon (optional)
   - **Authorized Groups**: Permission restriction (optional)
3. Save

### Editing Existing Items

1. Click the menu item in the admin list
2. Modify fields as needed
3. Save

Common changes:

- **Reorder**: Change Display Order value
- **Hide/Show**: Change Logged In status or Authorized Groups
- **Update link**: Change to new page
- **Rename**: Change Label text

### Removing Items

Delete or disable a menu item by:

- Setting Logged In to a value that matches no users (e.g., "None")
- Actually deleting it from the database

Deleting is clean and immediate. The item disappears from all menus instantly.

## Best Practices for Menu Organization

### DO

✅ **Use two entries** for items that need different behavior for logged-in vs. anonymous
✅ **Use display order increments of 10** to allow easy insertion (10, 20, 30, etc.)
✅ **Keep labels short** (2-3 words maximum)
✅ **Use Font Awesome icons** for visual consistency
✅ **Group related items** using parent-child relationships
✅ **Document custom menus** if you have special purpose menus
✅ **Review menus regularly** to remove unused items
✅ **Use Authorized Groups** to show/hide based on permission level

### DON'T

❌ **Don't hardcode menu links** if you're using Classic Menu
❌ **Don't forget the two-entry pattern** for different audiences
❌ **Don't use sequential display order** (use 10, 20, 30 not 1, 2, 3)
❌ **Don't use overly long labels** in menus
❌ **Don't nest too deeply** (more than 2-3 levels becomes hard to navigate)
❌ **Don't assume permission levels** without checking your app's scheme
❌ **Don't leave links pointing to deleted pages** (causes 404 errors)

## Common Menu Patterns

### Pattern 1: Simple Top-Level Navigation

```text
Home (ID 1, Order 0, Logged In: No)
Browse Cars (ID 2, Order 10, Logged In: No)
About (ID 3, Order 20, Logged In: No)
Contact (ID 4, Order 30, Logged In: No)
```

Displays as: Home | Browse Cars | About | Contact

### Pattern 2: User Account Dropdown

```text
Account (ID 10, Order 40, Logged In: Yes, Parent: 0)
├─ Profile (ID 11, Order 10, Parent: 10)
├─ Settings (ID 12, Order 20, Parent: 10)
└─ Logout (ID 13, Order 30, Parent: 10)
```

Displays as: Account → [Profile | Settings | Logout]

### Pattern 3: Different Catalog Links for Audiences

```text
Browse Cars - Anonymous (ID 20, Order 10, Logged In: No, Link: /cars.php)
My Cars - Owner (ID 21, Order 10, Logged In: Yes, Link: /dashboard/cars.php)
```

Same position, different link per audience.

### Pattern 4: Admin-Only Features

```text
Admin (ID 30, Order 80, Logged In: Yes, Parent: 0, Authorized: 2)
├─ Dashboard (ID 31, Order 10, Parent: 30, Authorized: 2)
├─ Manage Users (ID 32, Order 20, Parent: 30, Authorized: 2)
└─ Settings (ID 33, Order 30, Parent: 30, Authorized: 2)
```

Only users with permission level 2 see these items.

## Migration from Classic Menu

**Important**: Classic Menu is a legacy system. Modern UserSpice installations might use UltraMenu or other systems.

If your project uses Classic Menu and you're considering migration:

1. **Export current menus** from Classic Menu database
2. **Map to new system** (UltraMenu or other)
3. **Test thoroughly** - menus affect user experience
4. **Migrate gradually** if possible - test new system alongside old
5. **Update documentation** for your team

Most migrations preserve the menu structure but change the backend system.

## Troubleshooting Classic Menus

### Menu Item Not Appearing

Check:

1. **Logged In status** - Is it set for the correct audience?
2. **Authorized Groups** - Does the user's permission level match?
3. **Display Order** - Is it properly set (0, 10, 20, etc.)?
4. **Parent ID** - If nested, does the parent exist?

### Menu Item Points to Wrong Link

Solution: Edit the item and verify the **Link** field is correct. Save and check site immediately.

### Items Appearing in Wrong Order

Solution: Review **Display Order** values. They should be evenly spaced (10, 20, 30) not random numbers (15, 7, 42).

### Icon Not Displaying

Check:

1. **Icon Class** field has valid Font Awesome class
2. Font Awesome CSS is loaded on the page
3. Icon class syntax is correct (e.g., `fa fa-car` not just `car`)

## Integration with Other Systems

### Working with Page Manager

Classic Menu links should point to pages registered in Page Manager when possible. This ensures:

- Page Manager knows where menu items lead
- Access control is properly enforced
- Audit logs track navigation

### Working with Permissions

Menu visibility respects the permission system:

- Items with `Authorized Groups = 2` only show to admin (permission level 2)
- Items with `Logged In: Yes` only show when user is authenticated
- Items with no authorized groups show to everyone at that access level

## Exporting and Backing Up Menus

Since menus are database-driven, regular backups are important:

```bash
# Backup the menu table
mysqldump -u username -p databasename menus > menus_backup.sql

# Restore from backup
mysql -u username -p databasename < menus_backup.sql
```

Keep backups whenever making significant menu changes.

## Summary: When to Use Classic Menu

Use Classic Menu when you need to:

- Show different navigation to different user types
- Allow administrators to modify navigation without code
- Support multiple menu structures (public, authenticated, admin)
- Leverage the simple parent-child hierarchy system

Consider alternatives (UltraMenu, custom navigation) when you need:

- Advanced templating or custom rendering
- Complex permission schemes beyond permission levels
- Mega-menus or other advanced features
- Programmatic menu generation

---

**Last Updated**: 2026-02-03
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed

**Previous**: [Page-Manager](Page-Manager) | **Home**: [Home](Home) | **Next**: [Developer-Tools](Developer-Tools)
