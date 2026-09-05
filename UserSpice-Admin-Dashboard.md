# UserSpice Admin Dashboard

The UserSpice Admin Dashboard is the control center for system administration. It provides consolidated management of pages, permissions, navigation menus, and system logs. Understanding how the dashboard works is essential for both administrators who maintain the system and developers who build features.

<img width="1262" height="613" alt="Screenshot 2026-02-03 at 7 45 31 AM" src="https://github.com/user-attachments/assets/cde0a0f1-f61c-4c08-8c2c-7cb165bd83fa" />

## What Is the Admin Dashboard?

The Admin Dashboard is a set of interconnected administration tools that let you:

- Register and monitor application pages
- Define what users can access (permissions and access levels)
- Configure navigation menus that show to different audiences
- Audit system activity through comprehensive logging

Think of the dashboard as having four main workbenches:

1. **Page Manager** - Where pages get registered and monitored
2. **Permissions** - Where you define what each user group can access
3. **Menus (Classic Navigation)** - Where you build navigation for different user audiences
4. **System Logs** - Where you review all system activity

## The Four Key Sections

### Page Manager

**Purpose**: Register pages in the system and control their access levels.

**What it does**:

- Maintains a registry of all application pages and their metadata
- Links physical files (like `cars/list.php`) to system identifiers
- Assigns public or private access levels to pages
- Supports internationalization through language keys
- Monitors folders to track which pages exist in the filesystem

**Key concept**: Pages must be registered before UserSpice enforces access control on them. An unregistered page loads normally, but a registered private page will block access for unauthorized users.

**Relates to Elan Registry**: The registry application has many pages for managing cars and owners. These pages are registered so that only appropriate users can access them. For example, admin pages are marked as private (accessible only to administrators), while public catalog pages are marked as public.

### Permissions

**Purpose**: Define what users can do based on their role or permission level.

**What it does**:

- Creates permission categories that group related capabilities
- Assigns permission levels to user accounts (e.g., "Admin", "Editor", "Viewer")
- Controls access to pages and features
- Works with Page Manager to enforce access control

**Key concept**: Permissions in UserSpice are number-based (typically 0 = regular user, 1 = moderator, 2 = admin). The system compares a user's permission level against page requirements to decide who gets access.

**Relates to Elan Registry**: Different user types need different access. Registry owners should be able to manage their own cars but not others'. Administrators should access all management features. Permissions define these boundaries.

### Menus (Classic Navigation)

**Purpose**: Build database-driven navigation menus shown to different audiences.

**What it does**:

- Creates hierarchical menu structures (parent and child menu items)
- Displays different menus to logged-in vs. anonymous users
- Controls menu visibility based on user permissions
- Supports Font Awesome icons for menu items
- Uses an ordering system (10, 20, 30...) for easy insertion

**Key concept**: The "Classic Menu" system is database-driven, meaning navigation items are stored in the database rather than hardcoded. This allows menus to change without code changes. Many menu items appear twice in the database: once for anonymous visitors and once for logged-in users, each with potentially different links or visibility.

**Relates to Elan Registry**: The registry displays different navigation to different users. Anonymous visitors see a public catalog menu, while logged-in owners see additional options for managing their cars. Administrators see extra admin menu items.

### System Logs

**Purpose**: Record and review all significant system activity.

**What it does**:

- Logs user actions (login, changes to data, errors)
- Records admin actions (changes to permissions, page settings, menu changes)
- Provides searchable records by user, date, action type, or category
- Includes structured data (JSON) for detailed troubleshooting
- Enables audit trails for compliance and security

**Key concept**: Every significant action in the system generates a log entry. This creates an audit trail you can review to understand what happened, when, and by whom.

**Relates to Elan Registry**: When a car is transferred between owners, logged in. When an administrator deletes a car record, logged in. When a user updates their profile, logged in. This creates a complete record of all registry changes.

## How the Sections Work Together

```text
User accesses a page
         ↓
[Page Manager] checks: Is this page registered?
         ↓
[Permissions] checks: Does user have required permission level?
         ↓
Navigation shows appropriate menu items
(different items based on [Menus] configured for user type)
         ↓
Action logged by [System Logs]
```

### Workflow Example: Owner Accessing Their Car List

1. **Owner logs in** to the registry
2. **Page Manager** checks the cars/list.php page—it's registered as private
3. **Permissions system** verifies the user has permission level 1+ (not anonymous)
4. **Menus system** displays the owner's navigation menu (showing "My Cars" and "Add Car" options)
5. **System Logs** records the login event
6. **Owner views their cars** and decides to edit one
7. **Page Manager** again verifies access to the edit page
8. **Permissions system** confirms the owner owns this car
9. **System Logs** records the edit action with details

## Navigation Structure

The Admin Dashboard is typically accessed through:

- **UserSpice Control Panel** > Admin section (for administrators)
- URL pattern: `yourdomain.com/users/admin/`

Within the dashboard, you'll find each major section as a separate page or tab:

- Page Manager configuration tool
- Permission level management
- Menu builder or menu list
- Log viewer with search functionality

## Key Concepts for Developers

### Public vs. Private Pages

**Public pages** (registration, login, catalog):

- Accessible to anyone, logged in or not
- No permission check enforced by the system
- Examples: Homepage, car catalog view, contact form

**Private pages** (admin, owner profiles, settings):

- Require a minimum permission level to access
- System blocks unauthorized access
- Examples: Admin management pages, owner account settings

In code, you enforce this using `securePage()` function. The dashboard configuration determines what level is required.

### Access Levels

UserSpice uses numeric permission levels:

- **0** = Regular users (default for new accounts)
- **1** = Moderators or elevated users
- **2** = Administrators (full system access)

Pages specify minimum permission level required. A page marked as "2" blocks users with permission level 0 or 1.

### Language Keys for Internationalization

Pages can have optional language keys (like `page_cars_list`) that connect to translation strings. This allows the same page to display different text based on the user's language setting. Page Manager stores these keys, and the application uses them to load appropriate translations.

### Folder Monitoring

Page Manager can monitor folders (paths like `/app/cars/`) and automatically detect which PHP files exist there. This helps keep the page registry in sync with the actual filesystem. A page appears in the "path array" (a UserSpice configuration) to be monitored.

## When You Need the Admin Dashboard

### As an Administrator

You'll use the dashboard to:

- Add new pages to the system when developers create them
- Change access levels (promoting users, changing what pages are public/private)
- Build or modify navigation menus for different user types
- Review logs when users report issues or need audit trails
- Manage user permissions and roles

### As a Developer

You'll reference the dashboard to:

- Understand what pages are registered and their access requirements
- Know what permission levels correspond to user types
- See how the permission system enforces access control (so you can use it correctly in code)
- Review logs to understand user interactions and troubleshoot issues
- Plan permission requirements when designing new features

## Security Considerations

The dashboard itself is typically restricted to administrators only. The pages and permissions you configure here directly affect security, so:

- Double-check permission levels when marking pages as private
- Understand that unregistered pages are not protected by the permission system
- Review logs regularly to detect unauthorized access attempts
- Use the menu system to guide users to appropriate features for their role

## Best Practices

1. **Register all administrative pages** as private with appropriate permission levels
2. **Create separate menu items** for different user types (logged-in vs. anonymous)
3. **Review logs regularly** to audit system activity
4. **Update the page registry** when developers add new pages
5. **Document custom permission levels** so developers understand access requirements
6. **Keep menus organized** using the display order system (10, 20, 30...) to allow easy insertion

## Next Steps

To understand the dashboard sections in detail:

- [Page Manager](Page-Manager) - Deep dive on page registration and routing
- [Navigation and Menus](Navigation-and-Menus) - How navigation is configured
- [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control) - How the permission system works in code

---

**Last Updated**: 2026-02-03
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review

**Previous**: [Customization and Integration Patterns](Customization-and-Integration-Patterns) | **Home**: [Home](Home) | **Next**: [Page-Manager](Page-Manager)
