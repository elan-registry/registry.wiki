# Users, Profiles, and the Owner Concept

This page clarifies the terminology around users, profiles, and owner data in Elan Registry.

## Terminology Standards: Users vs Owners

This is the **most important concept** for working with Elan Registry!

### Users = Authentication & Sessions

**Definition**: A "User" in Elan Registry is an **authenticated account** in the UserSpice framework.

**Technical Details**:
- Stored in `users` table
- Manages login/logout and sessions
- Contains credentials (email, password)
- Represents active authentication session
- Provided by `$user` global (UserSpice User object)

**When to Use**: Authentication context, session management, login checks

```php
// User object - authentication
if ($user->isLoggedIn()) {
    $userId = (int)$user->data()->id;
    $username = $user->data()->username;
    $email = $user->data()->email;
}
```

### Owners = Business Domain

**Definition**: An "Owner" in Elan Registry is a **car registry participant** who owns or manages Elan vehicles.

**Technical Details**:
- Primarily business logic concept
- May have extended profile data (location, website, bio)
- Represents a person in the car registry context
- Could be referred to as "participant" or "member"

**When to Use**: Car ownership, registry operations, business logic

```php
// Owner object - business logic
$owner = new ElanRegistryOwner($userId);
$ownerData = $owner->data();
// Data: id, username, email, fname, lname, city, state, country, website
```

### Side-by-Side Comparison

| Aspect | User | Owner |
|--------|------|-------|
| **Source** | UserSpice framework | Custom class (ElanRegistryOwner) |
| **Database Table** | `users` | `users` + `profiles` |
| **Fields** | id, email, username, password, permissions | id, email, username, fname, lname, city, state, country, website, etc |
| **Used For** | Authentication, sessions, login | Car registry operations, business logic |
| **Access** | `$user` global | `ElanRegistryOwner` class or `getUserWithProfile()` |
| **Example** | "User logged in successfully" | "Owner transferred car to another owner" |

## UserSpice User Class

### The $user Global

**What It Is**: UserSpice's main authentication object

**How to Use**:
```php
// Check if logged in
if ($user->isLoggedIn()) {
    echo "User is logged in";
}

// Get current user's data
$userData = $user->data();

// Access specific fields
$userId = (int)$user->data()->id;
$username = $user->data()->username;
$email = $user->data()->email;
$permissions = $user->data()->permissions;
```

### Key Methods

```php
// Check authentication
$user->isLoggedIn()          // Returns bool

// Get user data
$user->data()                // Returns user object
$user->find($userId)         // Find user by ID
$user->findByEmail($email)   // Find user by email

// Session management
$user->logout()              // Logout current user
```

### User Data Structure

**Table**: `users`

```sql
id              INT - Unique identifier
username        VARCHAR - Login username
email           VARCHAR - Email address
password        VARCHAR - Hashed password
fname           VARCHAR - First name
lname           VARCHAR - Last name
permissions     INT - Permission level (1, 2, 3)
verified        INT - Email verified (0 or 1)
last_login      DATETIME - Last login timestamp
created_at      DATETIME - Account creation date
```

### Important Note

The User object contains **authentication data only**. For extended profile information (location, website, bio), you need the profiles table.

## Profiles Table

### Purpose and Structure

**What It Is**: Extended user information beyond authentication

**Table**: `users.profiles`

```sql
id              INT - Unique identifier
user_id         INT - Foreign key to users.id
city            VARCHAR - City
state           VARCHAR - State/Province
country         VARCHAR - Country
lat             DECIMAL - Latitude
lon             DECIMAL - Longitude
website         VARCHAR - Website URL
bio             TEXT - Biography
created_at      DATETIME - Profile creation date
updated_at      DATETIME - Last update date
```

### Relationship

**One-to-One**: Each user can have one profile

```
users table          profiles table
┌──────────┐         ┌──────────┐
│ id    = 5├────────→│ user_id=5│
│ username │         │ city     │
│ email    │         │ country  │
└──────────┘         └──────────┘
```

### Important Note

**Profiles are NOT automatically loaded** when you access the User object.

This is intentional—it avoids unnecessary database queries.

## The getUserWithProfile() Function

**Purpose**: Get combined user + profile data in one efficient operation

**Signature**:
```php
getUserWithProfile(int $user_id): ?object
```

**Returns**: Object with both user and profile fields (or null if user not found)

**Location**: `usersc/includes/custom_functions.php`

### What It Does

**Under the Hood**:
```php
// Performs single SQL query:
SELECT u.*, p.city, p.state, p.country, p.lat, p.lon, p.website
FROM users u
LEFT JOIN profiles p ON u.id = p.user_id
WHERE u.id = ?
```

**Returns Combined Object**:
```php
$owner = getUserWithProfile(5);

// Has all user fields:
$owner->id
$owner->username
$owner->email
$owner->fname
$owner->lname

// Plus all profile fields:
$owner->city
$owner->state
$owner->country
$owner->lat
$owner->lon
$owner->website
```

### Usage Examples

```php
// Get current user with profile
$currentUser = getUserWithProfile((int)$user->data()->id);
echo $currentUser->city;  // Can access profile fields

// Get specific user's profile
$carOwner = getUserWithProfile($carData->owner_id);
if ($carOwner) {
    echo "Car owned by {$carOwner->fname} from {$carOwner->city}";
}

// Check if user has location data
if (!empty($carOwner->city)) {
    // Show location
} else {
    // Location not set
}

// In templates
<?php
$owner = getUserWithProfile($carData->owner_id);
if ($owner):
?>
    <div class="owner-card">
        <h3><?=$owner->fname?> <?=$owner->lname?></h3>
        <p><?=$owner->city?>, <?=$owner->state?>, <?=$owner->country?></p>
        <?php if ($owner->website): ?>
            <a href="<?=$owner->website?>">Visit Website</a>
        <?php endif; ?>
    </div>
<?php endif; ?>
```

### Why Use This Instead of Manual JOIN?

```php
// ❌ WRONG - Don't manually JOIN tables
$result = $db->query(
    "SELECT u.*, p.* FROM users u
     LEFT JOIN profiles p ON u.id = p.user_id
     WHERE u.id = ?",
    [$userId]
);
$owner = $result->first();

// ✅ CORRECT - Use helper function
$owner = getUserWithProfile($userId);

// ADVANTAGES:
// - Single function call
// - Cached/optimized query
// - Consistent pattern
// - Tested and maintained
// - Easier to refactor later
```

## ElanRegistryOwner Class

### Purpose

Wrapper around UserSpice User object that adds **business logic** specific to the car registry.

**Location**: `usersc/classes/ElanRegistryOwner.php`

### What It Provides

Business operations on owner data:
- Find owner by ID
- Get owner data (user + profile combined)
- Create new owner
- Update owner data
- Check owner existence

### Usage

```php
// Create owner object
$owner = new ElanRegistryOwner($userId);

// Get owner data
$ownerData = $owner->data();
echo $ownerData->username;
echo $ownerData->city;

// Check if owner exists
if ($owner->exists()) {
    // Owner found
}

// Static helper - get profile
$profile = ElanRegistryOwner::getOwnerProfile($userId);
```

### Example in Context

```php
<?php
require_once '../../users/init.php';

// Get car
$car = new Car($carId);

// Get car owner using helper
$owner = getUserWithProfile($car->data()->owner_id);

if ($owner) {
    echo "Car owned by: {$owner->fname} {$owner->lname}";
    echo "Location: {$owner->city}, {$owner->country}";

    // Or using class
    $ownerObj = new ElanRegistryOwner($owner->id);
    $ownerData = $ownerObj->data();
}
?>
```

## Data Synchronization

### Owner Denormalization

Car table contains **denormalized owner data**:

```sql
cars table:
id
chassis
model_name
owner_id        ← User ID (FK to users table)
owner_location  ← Cached location from profiles
owner_name      ← Cached name from users
```

### Why Denormalize?

**Performance**: Avoid JOIN for common queries

```php
// Fast - no JOIN needed
SELECT id, chassis, owner_location FROM cars WHERE verified = 1 LIMIT 10;

// vs

// Slow - requires JOIN
SELECT c.id, c.chassis, p.city FROM cars c
JOIN users u ON c.owner_id = u.id
LEFT JOIN profiles p ON u.id = p.user_id
LIMIT 10;
```

### How Synchronization Works

**Database Triggers** automatically sync owner data:

```sql
-- When user is updated, sync to cars table
CREATE TRIGGER sync_user_to_cars
AFTER UPDATE ON users
FOR EACH ROW
  UPDATE cars SET owner_name = NEW.fname
  WHERE owner_id = NEW.id;

-- When profile is updated, sync to cars table
CREATE TRIGGER sync_profile_to_cars
AFTER UPDATE ON profiles
FOR EACH ROW
  UPDATE cars
  SET owner_location = NEW.city
  WHERE owner_id = NEW.user_id;
```

### Important: Never Manually Update Denormalized Data

**❌ WRONG - Don't update denormalized fields directly**:
```php
// Don't do this!
$db->query(
    "UPDATE cars SET owner_location = ? WHERE id = ?",
    [$newCity, $carId]
);
// Triggers will overwrite it!
```

**✅ CORRECT - Update source data, triggers sync**:
```php
// Update user profile
$db->query(
    "UPDATE profiles SET city = ? WHERE user_id = ?",
    [$newCity, $userId]
);
// Trigger automatically updates cars table
```

## Practical Examples

### Example 1: Display Car with Owner Info

```php
<?php
$car = new Car($carId);
$carData = $car->data();

// Get owner with profile
$owner = getUserWithProfile($carData->owner_id);
?>

<div class="car-card">
    <h2><?=$carData->model_name?> (<?=$carData->chassis?>)</h2>

    <div class="owner-info">
        <h3>Owned by</h3>
        <p><?=$owner->fname?> <?=$owner->lname?></p>
        <p><?=$owner->city?>, <?=$owner->state?>, <?=$owner->country?></p>
    </div>
</div>
```

### Example 2: Edit Owner Profile

```php
<?php
$userId = (int)$user->data()->id;
$owner = getUserWithProfile($userId);

if ($method === 'POST') {
    // Update profile
    $db->query(
        "UPDATE profiles SET city = ?, state = ?, country = ? WHERE user_id = ?",
        [
            Input::sanitize('city'),
            Input::sanitize('state'),
            Input::sanitize('country'),
            $userId
        ]
    );

    // Data synced automatically by triggers
    logger($userId, LogCategories::LOG_CATEGORY_ACTION, "Updated profile");
    ApiResponse::success('Profile updated')->send();
}
?>

<form method="POST">
    <?=Token::generate('edit_profile')?>

    <label>City</label>
    <input type="text" name="city" value="<?=$owner->city??''?>">

    <label>State</label>
    <input type="text" name="state" value="<?=$owner->state??''?>">

    <label>Country</label>
    <input type="text" name="country" value="<?=$owner->country??''?>">

    <button type="submit">Save</button>
</form>
```

### Example 3: Check if User Can Edit

```php
<?php
$carId = (int)Input::get('id');
$car = new Car($carId);

$currentUserId = (int)$user->data()->id;
$carOwnerId = (int)$car->data()->owner_id;

// User can edit if they own car or are admin
$canEdit = ($currentUserId === $carOwnerId) || hasPerm([2]);

if (!$canEdit) {
    ApiResponse::forbidden('You cannot edit this car')->send();
}

// User can edit
?>
```

## What NOT to Do ⚠️

```php
// ❌ WRONG - Don't confuse User with Owner
$owner = $user;  // These are different concepts!
$ownerLocation = $user->data()->city;  // Won't work! User doesn't have city

// ❌ WRONG - Don't manually JOIN when helper exists
$result = $db->query(
    "SELECT u.*, p.* FROM users u
     LEFT JOIN profiles p ON u.id = p.user_id
     WHERE u.id = ?",
    [$userId]
);

// ❌ WRONG - Don't update denormalized fields directly
$db->query("UPDATE cars SET owner_location = ? WHERE id = ?",
    [$city, $carId]);

// ✅ CORRECT
$owner = getUserWithProfile($userId);  // Use helper
$db->query("UPDATE profiles SET city = ? WHERE user_id = ?",
    [$city, $userId]);  // Update source
```

## Migration Guide: From Manual JOINs to getUserWithProfile()

If you're refactoring code that uses manual JOINs:

**Before** (❌ Old Pattern):
```php
$result = $db->query(
    "SELECT u.id, u.username, u.email, u.fname, u.lname,
            p.city, p.state, p.country, p.lat, p.lon, p.website
     FROM users u
     LEFT JOIN profiles p ON u.id = p.user_id
     WHERE u.id = ?",
    [$userId]
);

$owner = $result->first();
echo $owner->username;
echo $owner->city;
```

**After** (✅ New Pattern):
```php
$owner = getUserWithProfile($userId);
echo $owner->username;
echo $owner->city;
```

**Benefits**:
- Single function call
- Better performance (optimized query)
- Easier to test
- Consistent pattern across codebase
- Easier to maintain

## Field Reference

### User Fields (from `users` table)

```php
$user = $user->data();
$user->id              // User ID
$user->username        // Login username
$user->email           // Email address
$user->fname           // First name
$user->lname           // Last name
$user->permissions     // Permission level (1, 2, 3)
$user->verified        // Email verified (0 or 1)
$user->last_login      // Last login time
```

### Profile Fields (from `profiles` table via getUserWithProfile)

```php
$owner = getUserWithProfile($userId);
$owner->city           // City
$owner->state          // State/Province
$owner->country        // Country
$owner->lat            // Latitude
$owner->lon            // Longitude
$owner->website        // Website URL
```

### Car Owner Fields (from `cars` table denormalized)

```php
$car = new Car($carId)->data();
$car->owner_id         // User ID (FK to users)
$car->owner_name       // Cached: user fname
$car->owner_location   // Cached: profile city
```

## Troubleshooting

### "Undefined property: city"

**Cause**: Using `$user` instead of `getUserWithProfile()`

**Solution**:
```php
// Wrong
$city = $user->data()->city;  // User doesn't have city!

// Correct
$owner = getUserWithProfile((int)$user->data()->id);
$city = $owner->city;
```

### Profile data not updating cars table

**Cause**: Not updating the profile source data

**Solution**:
```php
// Wrong - direct cars update
$db->query("UPDATE cars SET owner_location = ? WHERE id = ?", [$city, $carId]);

// Correct - update profile, triggers sync
$db->query("UPDATE profiles SET city = ? WHERE user_id = ?", [$city, $userId]);
```

### "Too many JOINs" in custom queries

**Cause**: Not using getUserWithProfile() helper

**Solution**: Use the helper function instead of custom JOINs

---

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.13.0 - v2.14.x
**UserSpice Version**: 6.0.3

**Previous**: [Page Security and Access Control](Page-Security-and-Access-Control)
**Next**: [Navigation and Menus](Navigation-and-Menus)
