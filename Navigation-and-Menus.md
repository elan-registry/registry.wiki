# Navigation and Menus

This page explains how UserSpice's database-driven menu system works and how Elan Registry implements navigation.

## Two Navigation Approaches

### Approach 1: Static Navigation

**When**: Navigation is hard-coded in template files

**Advantages**: Simple, no database queries, predictable

**Disadvantages**: Requires code changes to update menu

**Example**:

```php
<nav>
    <a href="/app/cars/">Cars</a>
    <a href="/app/contact/">Contact</a>
    <a href="/app/privacy.php">Privacy</a>
</nav>
```

### Approach 2: Database-Driven Navigation (Elan Registry Uses This)

**When**: Navigation is managed through database tables

**Advantages**:

- Change menus without code changes
- Permission filtering per item
- Hierarchical menu structure
- Admin panel management

**Disadvantages**: Requires database queries

**Elan Registry**: Uses database-driven menus configured in UserSpice admin

## Understanding Database Tables

### us_menus Table

**Purpose**: Define menu collections

**Example**:

| id | name | description |
| ---- | ------ | ------------- |
| 1 | Main Navigation | Site header menu |
| 2 | Footer Links | Footer menu |
| 3 | User Menu | Logged-in user dropdown |

**Query Example**:

```php
$menus = $db->query("SELECT * FROM us_menus")->results();
foreach ($menus as $menu) {
    echo $menu->name;  // "Main Navigation", etc
}
```

### us_menu_items Table

**Purpose**: Individual items within menus

**Structure**:

```sql
id              INT
menu_id         INT FK → us_menus.id
name            VARCHAR    -- Display text
link            VARCHAR    -- URL or page
icon            VARCHAR    -- Icon class
permissions     VARCHAR    -- CSV of permission levels
parent_id       INT        -- For hierarchy/submenus
position        INT        -- Sort order
visible         TINYINT    -- Show/hide
created_at      DATETIME
```

**Example Data**:

| id | menu_id | name | link | permissions | parent_id |
| ---- | --------- | ------ | ------ | ------------- | ----------- |
| 1 | 1 | Cars | /app/cars/ | 1,2,3 | NULL |
| 2 | 1 | My Profile | /app/profile.php | 1,2,3 | NULL |
| 3 | 1 | Admin | # | 2 | NULL |
| 4 | 1 | Users | /app/admin/users.php | 2 | 3 |

**Hierarchical Structure**:

```text
Admin (parent_id = NULL)
  ├─ Users (parent_id = 3)
  ├─ Settings (parent_id = 3)
  └─ Reports (parent_id = 3)
```

### Permission Filtering

**permissions column**: CSV of permission level IDs that can see item

```sql
permissions = "1,2,3"    -- All users see this
permissions = "2"        -- Admins only
permissions = "2,3"      -- Admins and Editors see this
permissions = ""         -- (empty) = public/all
```

## The Menu Class

### Creating a Menu Object

**Location**: `users/classes/Menu.php`

**Signature**:

```php
$menu = new Menu($id_or_name);
```

**Parameters**:

- `$id_or_name` - Menu ID (int) or name (string)

**Examples**:

```php
// By ID
$menu = new Menu(1);

// By name
$menu = new Menu('Main Navigation');
```

### Displaying a Menu

**Basic Usage**:

```php
<?php
$menu = new Menu('Main Navigation');
$menu->display();
?>
```

**Output**: HTML menu list with permission-filtered items

**With Options**:

```php
$menu = new Menu('Main Navigation');
$menu->display([
    'class' => 'navbar-nav',
    'item_class' => 'nav-item',
    'link_class' => 'nav-link',
    'active_class' => 'active'
]);
```

## How Permission Filtering Works

### Filtering Process

1. Menu class loads menu items from database
2. For each item, checks `permissions` field
3. If current user has one of the required permissions, item is shown
4. If user lacks permission, item is hidden
5. Logged-out users see only public items

### Permission Matching

```php
// Menu item has permissions = "2,3"
$menuItem->permissions = "2,3";

// Check if user (permission level 1) can see it
if (in_array(1, [2, 3])) {  // FALSE - user is hidden
}

// Check if user (permission level 2) can see it
if (in_array(2, [2, 3])) {  // TRUE - user sees it
}

// Check if user (permission level 3) can see it
if (in_array(3, [2, 3])) {  // TRUE - user sees it
}
```

### Logged-Out User Behavior

Logged-out users see menu items only if:

- Item has no permission restriction (empty permissions field), OR
- Item is explicitly marked public

## Elan Registry Navigation Implementation

### Navigation File Location

**Path**: `/usersc/templates/ElanRegistry/navigation.php`

**Purpose**: Render site-wide navigation menu

### How It Works

**File**: `/usersc/templates/ElanRegistry/navigation.php`

```php
<?php
// Load menu by name
$menu = new Menu('Main Navigation');

// Display with Bootstrap navbar classes
$menu->display([
    'class' => 'navbar-nav ml-auto',
    'item_class' => 'nav-item',
    'link_class' => 'nav-link'
]);
?>
```

**Output**: Bootstrap navbar with permission-filtered items

### Customizing the Navigation

**To Override Navigation**:

1. Create `/usersc/templates/ElanRegistry/navigation.php` (if not exists)
2. Customize the HTML and menu rendering
3. UserSpice will use your version

**Example Custom Navigation**:

```php
<?php
// /usersc/templates/ElanRegistry/navigation.php

// Get navigation menu
$menu = new Menu('Main Navigation');
$items = $menu->getItems();  // Get menu items array
?>

<nav class="navbar navbar-expand-lg navbar-light bg-light">
    <div class="container-fluid">
        <a class="navbar-brand" href="/">Elan Registry</a>

        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <?php foreach ($items as $item): ?>
                    <li class="nav-item">
                        <a class="nav-link" href="<?=$item->link?>">
                            <?=$item->name?>
                        </a>
                    </li>
                <?php endforeach; ?>
            </ul>
        </div>
    </div>
</nav>
```

## Managing Menus in Admin Panel

### Step-by-Step: Create a New Menu

### 1. Go to Admin Panel

- UserSpice Admin → Menus

### 2. Create Menu

- Click "Create New Menu"
- Name: "Main Navigation"
- Description: "Site header menu"
- Save

### 3. Add Menu Items

- Click "Add Item" to this menu
- Name: "Cars"
- Link: "/app/cars/"
- Permissions: "1,2,3" (all users)
- Position: 1
- Save

### 4. Add More Items

- Repeat for each menu item

### 5. Test in Code

```php
$menu = new Menu('Main Navigation');
$menu->display();
```

### Step-by-Step: Set Item Permissions

**Example**: Show "Admin Panel" only to admins

### 1. Open Menu Item

- Edit the "Admin Panel" item

### 2. Set Permissions

- Permissions field: "2" (admin only)
- Or "2,3" for admin and editor

### 3. Save

- Item now only shows to users with that permission level

### 4. Test

- As regular user: item hidden
- As admin: item visible

### Step-by-Step: Create Submenu

### 1. Create Parent Item

- Name: "Admin"
- Link: "#" (no direct link)
- Permissions: "2"

### 2. Create Child Items

- Name: "Users"
- Link: "/app/admin/users.php"
- Parent: "Admin"
- Permissions: "2"

**3. Result**:

```text
Admin
  ├─ Users
  ├─ Settings
  └─ Reports
```

## Complete Examples

### Example 1: Basic Menu Display

```php
<?php
// Load and display main navigation
$menu = new Menu('Main Navigation');
$menu->display([
    'class' => 'navbar-nav',
    'item_class' => 'nav-item',
    'link_class' => 'nav-link'
]);
?>
```

### Example 2: Custom Menu with Conditional Rendering

```php
<?php
// Load menu items
$menu = new Menu('Main Navigation');
$items = $menu->getItems();  // Get array of items
?>

<nav class="main-nav">
    <?php foreach ($items as $item): ?>
        <a href="<?=$item->link?>" class="nav-link <?php if ($item->active) echo 'active'; ?>">
            <?php if ($item->icon): ?>
                <i class="<?=$item->icon?>"></i>
            <?php endif; ?>
            <?=$item->name?>
        </a>
    <?php endforeach; ?>
</nav>
```

### Example 3: Multiple Menus on One Page

```php
<?php
// Header menu
$headerMenu = new Menu('Main Navigation');
echo '<header>';
$headerMenu->display(['class' => 'navbar-nav']);
echo '</header>';

// Footer menu
$footerMenu = new Menu('Footer Links');
echo '<footer>';
$footerMenu->display(['class' => 'footer-nav']);
echo '</footer>';
?>
```

### Example 4: User Menu Dropdown

```php
<?php
if ($user->isLoggedIn()) {
    $userMenu = new Menu('User Menu');
    ?>
    <div class="dropdown">
        <button class="btn dropdown-toggle">
            <?=$user->data()->username?>
        </button>
        <ul class="dropdown-menu">
            <?php
            foreach ($userMenu->getItems() as $item) {
                echo '<li><a class="dropdown-item" href="' . $item->link . '">' . $item->name . '</a></li>';
            }
            ?>
        </ul>
    </div>
    <?php
}
?>
```

## API Reference

### Menu Class Methods

```php
// Create menu
$menu = new Menu($id_or_name);

// Display menu (renders HTML)
$menu->display($options = []);

// Get menu items as array
$items = $menu->getItems();

// Get menu by ID
$menu = Menu::getMenuById($id);

// Get menu by name
$menu = Menu::getMenuByName($name);
```

### Menu Item Properties

```php
$item->id              // Item ID
$item->menu_id         // Parent menu ID
$item->name            // Display text
$item->link            // URL
$item->icon            // Icon class (if any)
$item->permissions     // CSV of permission IDs
$item->parent_id       // Parent item ID (for submenus)
$item->position        // Sort order
$item->visible         // Is visible (0 or 1)
$item->active          // Is current page (auto-set)
```

## Troubleshooting

### Menu Items Not Showing

**Check 1**: Is menu registered?

```php
// Verify menu exists
$menu = new Menu('Main Navigation');
$items = $menu->getItems();
if (empty($items)) {
    echo "Menu not found or has no items";
}
```

**Check 2**: Do items have correct permissions?

```php
// Check item permissions
foreach ($items as $item) {
    echo $item->name . " - Permissions: " . $item->permissions;
}
```

**Check 3**: Is user logged in?

```php
if (!$user->isLoggedIn()) {
    // Logged-out users see limited menus
}
```

### Permission Filtering Not Working

**Solution 1**: Check permissions CSV format

```php
// CORRECT: "1,2,3" (no spaces)
$item->permissions = "1,2,3";

// WRONG: "1, 2, 3" (has spaces)
$item->permissions = "1, 2, 3";  // This won't match!
```

**Solution 2**: Verify user's permission level

```php
$userPerms = $user->data()->permissions;
echo "User permission: " . $userPerms;  // Should be 1, 2, or 3
```

### Menu Not Displaying HTML

**Solution 1**: Check if menu items exist

```php
$menu = new Menu('Main Navigation');
if (!$menu->display()) {
    echo "Menu has no visible items for this user";
}
```

**Solution 2**: Verify menu rendering options

```php
// Add debug output
$menu->display([
    'class' => 'navbar-nav',
    'item_class' => 'nav-item',
    'link_class' => 'nav-link'
]);
```

## Best Practices

✅ **DO**:

- Use database menus for user-configurable navigation
- Set permissions on sensitive menu items
- Test menus with different user roles
- Use Menu class instead of hard-coding links
- Organize menus hierarchically (parent/child)

❌ **DON'T**:

- Hard-code menu items (use database-driven instead)
- Forget to set permissions on admin menu items
- Assume logged-out users see all menus
- Store menu HTML in database
- Cache menus without considering permission changes

## Elan Registry Navigation Customization

### Project-Owned Navigation Files

**`usersc/templates/customizer/file_nav_custom.php`** — The correct file for adding custom navigation items to the primary navigation bar.

- **Status**: Project-owned (tracked in git)
- **Purpose**: Extend the site-wide navigation with new links and menu structure
- **Notes**: Do NOT modify `usersc/templates/customizer/navigation.php` — it is an upstream UserSpice file managed by the template loader and should never be edited directly.

### Footer Injection via JavaScript

Custom footer links can be added via JavaScript without modifying upstream template files.

**Location**: `usersc/includes/footer.php`

**Pattern**: Inline JavaScript using DOM manipulation to inject footer links after UserSpice renders the footer. This approach:

- Avoids touching upstream template files
- Keeps custom content localized in a single location
- Works with the UserSpice template loader

### Navigation Customization Hierarchy

```mermaid
flowchart TD
    A["navigation.php<br/>Upstream UserSpice<br/>Do not edit"]
    B["file_nav_custom.php<br/>Project-owned<br/>Add custom nav items here"]
    C["UserSpice Admin DB<br/>Database-managed menus"]
    D["footer.php<br/>JS injection for footer links"]
    
    A -->|"Template loader includes"| B
    A -->|"Renders items from"| C
    D -->|"Injects custom links into"| Footer["Footer<br/>After rendering"]
    
    style A fill:#f9f9f9,stroke:#999
    style B fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style C fill:#f9f9f9,stroke:#999
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Footer fill:#f0f0f0,stroke:#666
```

---

## Links to Official Documentation

- [UserSpice Menu System](https://userspice.com/kb/menus/)
- [UserSpice Permissions](https://userspice.com/kb/permissions/)

---

**Last Updated**: 2026-07-13
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.0.3
**Content-Review-Status**: Needs Review — not verified against code in the 2026-08-17 pass

**Previous**: [Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept)
**Next**: [Customization and Integration Patterns](Customization-and-Integration-Patterns)
