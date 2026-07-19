# Elan Registry: Architecture and Database Design

**Last Updated:** 2026-07-19 (v2.27.0 — CarConcurrentModificationException, CSP per-request nonce, ChassisValidator character-set guard, CarImageProcessor validation methods)

## Overview

The Elan Registry is a PHP-based car registry web application built on the UserSpice 6
authentication framework. The system manages a database of Lotus Elan and Elan +2 vehicles
with comprehensive owner, transaction, and technical documentation.
It's hosted at <https://elanregistry.org> with global CDN distribution via Cloudflare.

**Key Facts:**

- **Language:** PHP 8.2+
- **Database:** MySQL 8.0+ with Phinx migrations (v2.26.2+)
- **Template Framework:** Bootstrap 5.3.3 (Customizer template with `elanregistry` child
  theme)
- **Authentication:** UserSpice 6 framework
- **Real-time Features:** WebSocket notifications, live connection status
- **Environment Configuration:** `.env` file via `vlucas/phpdotenv`

---

## Directory Structure

### Root Level

```text
elanregistry/
├── /app/                   # Main application pages and controllers
├── /docs/                  # User-facing documentation system
├── /error/                 # Branded HTTP error pages (403, 404, 500)
├── /users/                 # UserSpice 6 framework (READ-ONLY - never edit)
├── /usersc/                # UserSpice customizations and overrides
├── /userimages/            # User-uploaded car photos
├── /tests/                 # PHPUnit and Playwright test suites
├── /scripts/               # Utility scripts (setup, migrations, tools)
├── /database/              # Database schemas, migrations, seed data
├── /wiki/                  # GitHub wiki pages (separate git repo)
├── z_us_root.php           # UserSpice core configuration
├── header.php              # Global page header with CDN settings
├── footer.php              # Global page footer with API client
└── .env                    # Environment configuration (chmod 600)
```

### /app/ — Application Pages

Main application functionality organized by feature:

```text
/app/
├── /api/               # All AJAX/JSON endpoints, organized by resource (v2.25.3)
│   ├── /cars/          # Car CRUD, validation, history, models, transfers
│   │   ├── chassis-availability.php  # Chassis duplicate check
│   │   ├── chassis-lookup.php        # Chassis-to-car-ID lookup
│   │   ├── chassis-validate.php      # Full chassis format validation
│   │   ├── factory-list.php          # Factory records DataTable
│   │   ├── history.php               # Car ownership history
│   │   ├── list.php                  # Car listing DataTable
│   │   ├── models.php                # Model options by year
│   │   ├── save.php                  # Car save/update handler
│   │   └── transfer-request.php      # Ownership transfer request
│   ├── /contact/       # Contact form endpoints (auth-required; in $path)
│   │   ├── send-feedback.php         # Feedback form handler
│   │   └── send-owner-email.php      # Owner-to-owner email handler
│   ├── /shared/        # Public endpoints (no securePage(); not in $path)
│   │   ├── location-reverse.php      # Reverse geocoding via Nominatim
│   │   ├── location-search.php       # Location search via Nominatim/Photon
│   │   └── statistics.php            # Registry statistics data
│   └── /admin/         # Admin-only endpoints (no securePage(); not in $path; isAdmin() level-2 guard)
│       ├── process-settings.php      # Admin settings save (level 2 auth guard)
│       └── account-cleanup-data.php  # Account cleanup data API — DataTables feed + restore endpoint (v2.25.7)
├── /views/             # Reusable view partials (v2.25.3)
│   ├── /cars/          # Car page UI partials
│   │   ├── _car_hero_actions.php     # Car detail hero action buttons
│   │   ├── _factory_data_card.php    # Factory data card
│   │   └── _vehicle_info_card.php    # Vehicle info card
│   └── /email/         # App-domain transactional email templates
│       ├── _admin_to_owner.php
│       ├── _feedback.php
│       ├── _member_to_owner.php
│       ├── _transfer_admin.php
│       ├── _transfer_previous_owner.php
│       ├── _transfer_request.php
│       └── _transfer_response.php
├── /cars/              # Car registry management
│   ├── index.php       # List all cars (public); emits NEW_CAR_IDS for badge rendering
│   ├── details.php     # Single car detail view (public)
│   ├── edit.php        # Add/edit car form (authenticated)
│   └── factory.php     # Production Records reference (public)
├── /reports/           # Analytics and statistics
│   └── statistics.php  # Registry statistics dashboard page (public)
├── /admin/             # Admin pages and maintenance interface
│   ├── index.php              # Admin Dashboard: car and owner management (v2.25.3)
│   ├── maintenance.php        # Maintenance portal: health, backups, settings (v2.25.3)
│   ├── design-system.php      # Design System: CSS token reference (v2.25.3)
│   ├── /scripts/       # Administrative scripts (one-time + repeatable)
│   │   ├── /fix/       # One-time migration and fix scripts
│   │   │   ├── _TEMPLATE_Fix-Script.php
│   │   │   ├── _ARCHIVE/  # Archived/completed scripts
│   │   │   └── README.md
│   │   └── /maintenance/  # Repeatable maintenance tasks
│   │       ├── 21-Fix-Page-Permissions.php
│   │       ├── 24-Regenerate-Optimized-Thumbnails.php
│   │       └── .htaccess
│   ├── /includes/      # Admin tab content and modal templates
│   │   ├── tab-car_mgmt.php        # Car/owner relationships
│   │   ├── tab-manage_cars.php     # Manage cars interface
│   │   ├── tab-owner_mgmt.php      # Manage owners interface
│   │   ├── tab-health.php          # System health monitoring
│   │   ├── tab-maintenance.php     # Maintenance scripts portal
│   │   ├── tab-settings.php        # Configuration settings
│   │   ├── confirmation-modal.php  # Confirmation dialog
│   │   ├── input-modal.php         # Input prompt dialog
│   │   └── *.php (other includes)
│   ├── /assets/        # Admin page assets (CSS, JS, images)
│   └── /verify/        # Car verification workflow
├── /contact/           # Feedback and contact form pages
│   ├── index.php       # Feedback form (authenticated)
│   └── owner.php       # Owner contact form (authenticated)
└── /assets/            # First-party JS/CSS source and minified output
```

### /docs/ — Documentation System

The documentation system has been reorganized into four distinct categories with
different access levels and serving mechanisms:

```text
/docs/
├── /guides/                  # User how-to documentation
│   ├── index.php            # Guides index page
│   ├── ADD_CAR_GUIDE.md
│   ├── CAR_TRANSFER_USER_GUIDE.md
│   ├── CAR_TRANSFER_FAQ.md
│   ├── PRIVACY.md
│   └── /screenshots/        # Guide screenshot assets
├── /reference/              # Technical reference (native PHP pages)
│   ├── index.php           # Reference library index
│   ├── identification-guide.php   # Elan identification
│   ├── chassis-validation.php     # VIN/chassis validation
│   ├── paint-colors.php          # Original paint color data
│   ├── workshop.php              # Workshop resources
│   ├── technical-articles.php    # Technical articles collection
│   ├── /assets/            # PDF files for reference section
│   └── /images/            # Reference page images
├── /admin/                  # Admin documentation (admin access required)
│   ├── index.php           # Admin docs index
│   ├── CAR_TRANSFER_ADMIN_GUIDE.md
│   ├── CAR_TRANSFER_ADMIN_QUICK_REFERENCE.md
│   ├── CAR_TRANSFER_TROUBLESHOOTING.md
│   └── EMAIL_STYLING_GUIDELINES.md
├── /stories/               # Car history stories (markdown, no index)
│   ├── /assets/            # PDF files for stories section
│   └── *.md files
├── /development/           # Developer documentation (internal only)
│   ├── CLAUDE.md
│   ├── CODING_STANDARDS.md
│   ├── QUICK_REFERENCE.md
│   ├── DATABASE.md
│   ├── ENVIRONMENT.md
│   ├── DEPLOYMENT.md
│   ├── ERROR_HANDLING.md
│   ├── CLASSES.md
│   ├── USERSPICE_FUNCTIONS.md
│   ├── PAGE_LOADING_FLOW.md
│   ├── EMAIL_SYSTEM.md
│   └── /adr/              # Architecture Decision Records
├── /testing/              # Testing documentation
├── /assets/              # Legacy PDF fallback directory (deprecated)
├── /faq/                 # Legacy FAQ directory (deprecated)
├── car-stories.php       # Car stories listing page (public)
├── guide-viewer.php      # Markdown document viewer
├── pdf-viewer.php        # PDF viewer (reference, stories)
├── index.php             # Documentation hub landing page
├── README.md             # Documentation index and navigation guide
└── .htaccess            # URL redirects for documentation
```

#### Documentation Categories

**Guides** (`/docs/guides/`)

- User-facing how-to documentation
- Markdown files rendered via `guide-viewer.php`
- Public access (no authentication required)
- Includes: car registration, transfer procedures, privacy policy

**Reference** (`/docs/reference/`)

- Technical reference content
- Native PHP pages (not markdown)
- Public access
- Includes: identification guides, chassis validation, paint colors, technical articles
- Related to `/app/cars/factory.php` (Production Records)

**Admin** (`/docs/admin/`)

- Administration and maintenance procedures
- Markdown files rendered via `guide-viewer.php`
- Admin authentication required
- Includes: transfer procedures, admin workflows, troubleshooting

**Stories** (`/docs/stories/`)

- Individual car history narratives
- Listed via `/docs/car-stories.php`
- Markdown files
- No central index (individual story links only)

#### Document Routing

The documentation system uses two main viewer pages:

1. **`guide-viewer.php`** — Renders markdown documents with authentication checks
   - Serves: `/docs/guides/` and `/docs/admin/`
   - Handles breadcrumbs, titles, and styling

2. **`pdf-viewer.php`** — Embeds PDF documents
   - Accepts `subdir` parameter (allowlisted: `reference`, `stories`)
   - Maps legacy `/docs/assets/` URLs to new locations
   - Provides PDF.js viewer with controls

Note: The `reference` section uses standalone PHP pages for native rendering.

#### URL Redirects

Old documentation URLs redirect automatically via `/docs/.htaccess`.

### /usersc/ — Custom Application Code

Contains all custom classes, helpers, plugins, and template overrides:

```text
/usersc/
├── account.php           # Full-page account/profile override (v2.25.1)
├── /classes/              # Custom application classes
│   ├── Owner.php         # Owner profile entity (ElanRegistry\Owner)
│   ├── ApiResponse.php   # Standardized API response format
│   ├── LocationService.php   # OpenStreetMap integration
│   ├── LogCategories.php   # Log category constants
│   ├── OwnerView.php     # Static owner display utilities (v2.25.1)
│   ├── CarView.php       # Car photo carousel and display utilities
│   ├── /Car/                 # Car subsystem classes (ElanRegistry\Car\)
│   │   ├── Car.php           # Car registry entity (ElanRegistry\Car\Car)
│   │   ├── CarShowcaseService.php   # Homepage showcase pool builder (v2.25.1)
│   │   ├── CarAdministrationService.php
│   │   ├── CarDataTablesService.php
│   │   ├── CarImageProcessor.php
│   │   ├── CarRepository.php
│   │   └── FactoryDataFormatter.php
│   ├── /Transfer/            # Transfer workflow services (v2.25.3)
│   │   └── TransferEmailService.php  # Transfer email notifications with injectable deps
│   ├── /Exceptions/          # Typed exception hierarchy (24 classes)
│   │   └── ...               # CarNotFoundException, ImageProcessingException, etc.
│   └── ...
├── /plugins/             # UserSpice plugins (Brevo email, etc.)
├── /templates/           # Template overrides and customizations
│   └── /customizer/      # Active template (Bootstrap 5.3.3)
│       └── file_nav_custom.php  # Project-owned navigation
├── /js/                  # Self-hosted third-party JS libraries
├── /css/                 # Self-hosted third-party CSS libraries
├── /includes/            # Include files and helpers
│   ├── server_globals.php    # Validated $_SERVER globals
│   ├── elanregistry_prep.php # Per-page initialization
│   ├── footer.php            # Footer includes (JS injection point)
│   └── rate_limits.php       # Rate limiting helpers
└── /views/               # UserSpice framework views only (v2.25.3)
    ├── _email_template_*.php  # Framework account email templates
    ├── _forgot_password*.php  # Password reset views
    └── _join.php             # Registration view
```

> **v2.25.3:** App-domain email templates moved to `app/views/email/`. Car page
> partials (`_vehicle_info_card.php`, `_factory_data_card.php`, `_car_hero_actions.php`)
> moved to `app/views/cars/`. `usersc/views/` and `usersc/includes/partials/` now
> contain only UserSpice framework files.

### app/api/ — AJAX JSON Endpoints (v2.25.3)

All AJAX endpoints live under `app/api/`, organised by resource. Every endpoint
returns `{success, message, ...data}` JSON via `ApiResponse` (see [ADR-004](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-004-standardize-api-architecture-pattern-a-responses.md)).

```mermaid
graph TD
    api["app/api/"]
    api --> cars["cars/<br>car CRUD & lookup"]
    api --> contact["contact/<br>contact forms (auth-required)"]
    api --> shared["shared/<br>public endpoints"]
    api --> admin["admin/<br>admin-only"]

    cars --> cars_list["list.php<br>DataTables"]
    cars --> cars_save["save.php<br>create/update"]
    cars --> cars_history["history.php"]
    cars --> cars_models["models.php"]
    cars --> cars_factory["factory-list.php"]
    cars --> cars_chassisA["chassis-lookup.php"]
    cars --> cars_chassisB["chassis-validate.php"]
    cars --> cars_chassisC["chassis-availability.php"]
    cars --> cars_transfer["transfer-request.php"]

    contact --> contact_fb["send-feedback.php<br>(calls securePage)"]
    contact --> contact_owner["send-owner-email.php<br>(calls securePage)"]

    shared --> shared_stats["statistics.php"]
    shared --> shared_locR["location-reverse.php"]
    shared --> shared_locS["location-search.php"]

    admin --> admin_settings["process-settings.php<br>(admin-only, level 2)"]

    style contact_fb fill:#e8f4f8
    style contact_owner fill:#e8f4f8
    style admin_settings fill:#fce8e8
```

Only `app/api/contact/` is registered in `z_us_root.php`'s `$path` array —
both contact endpoints call `securePage()`. All other `app/api/*` endpoints
authenticate inline (or are public in the case of `shared/`) and must NOT
call `securePage()`.

### /users/ — UserSpice Framework (Read-Only)

The UserSpice 6 framework directory. **Never edit files in `/users/`** — modifications
break framework compatibility during updates. Use `/usersc/` for all customizations.

Key framework locations:

- `/users/admin.php` — UserSpice admin dashboard
- `/users/account.php` — User account management
- `/users/login.php`, `/users/join.php`, `/users/logout.php` — Authentication

---

## Admin Panel Architecture (v2.20.0, renamed v2.25.3)

The admin interface consists of three pages under `app/admin/`:

### Admin Dashboard (`index.php`) [renamed v2.25.3]

Previously `manage-consolidated.php`. **Purpose:** Day-to-day car and owner administration.

**Access:** Admin authentication required via UserSpice permission system.

**Tabs:**

- **Car/Owner Relationships** — Link cars to owners, handle transfers, manage
  relationships
- **Manage Cars** — Full car record editing, deletion, status management
- **Manage Owners** — Owner profile management, contact info, preferences
- **Account Cleanup** [NEW v2.25.7] — Find unverified/verified ownerless accounts past a configurable inactivity threshold, archive them to `deleted_accounts_archive`, and support restore for GDPR compliance

**Includes:**

- `tab-car_mgmt.php` — Car/owner relationship interface
- `tab-manage_cars.php` — Car management interface
- `tab-owner_mgmt.php` — Owner management interface
- `tab-account_cleanup.php` [NEW v2.25.7] — Account archival and restoration interface
- Plus supporting include files for form processing

### Maintenance Portal (`maintenance.php`) [renamed v2.25.3]

Previously `manage-maintenance.php`. **Purpose:** System maintenance, monitoring, backups, and configuration.

**Access:** Admin authentication required via UserSpice permission system.

**Tabs:**

- **Health** (`tab-health.php`) — Read-only system health monitoring
  - Database status and statistics
  - Backup storage monitoring
  - Pending migration scripts list (from `/app/admin/scripts/fix/`)
  - All data is read-only; no state changes

- **Maintenance** (`tab-maintenance.php`) — Maintenance and backup operations
  - One-time fix scripts (from `/app/admin/scripts/fix/`)
  - Repeatable maintenance tasks (from `/app/admin/scripts/maintenance/`)
  - Database backup/restore operations
  - Schema operations and migrations
  - State-changing operations performed via AJAX endpoints

- **Configuration** (`tab-settings.php`) — ElanRegistry settings
  - CDN URLs (bootstrap, jQuery, fonts, custom CSS)
  - Media and storage settings
  - Email service configuration

**Includes:**

- `tab-health.php` — System health monitoring
- `tab-maintenance.php` — Maintenance scripts portal
- `tab-settings.php` — Configuration management
- `confirmation-modal.php` — Confirmation dialog for destructive operations
- `input-modal.php` — Input prompt dialog for backup naming

### Design System (`design-system.php`) [renamed v2.25.3]

Previously `color-preview.php`. **Purpose:** Living CSS token reference showing all `--er-*` design tokens.
Accessible to Editor-level users and above. Linked from admin navigation.

### Administrative Scripts (v2.20.0)

Scripts are organized into two directories under `/app/admin/scripts/`:

#### Fix Scripts (`/app/admin/scripts/fix/`)

**Purpose:** One-time migration and cleanup scripts that run at most once per
installation.

**Storage:** Database table `fix_script_runs` tracks completion status.

**Scripts:**

- Numbered format: `##-Descriptive-Name.php`
- Template: `_TEMPLATE_Fix-Script.php` for new scripts
- Archive: `_ARCHIVE/` directory for completed/obsolete scripts

**Access:**

- Via tab-maintenance.php interface (recommended)
- Direct URL access via numbered filenames
- `.htaccess` blocks access to `_TEMPLATE*.php` and directory listing
- Requires UserSpice authentication

**Features:**

- Progress tracking in `fix_script_runs` table
- Run status indicators (✅ run, ➖ never run)
- Transaction support for atomic operations
- Comprehensive error handling and logging
- Completion reporting

#### Maintenance Tasks (`/app/admin/scripts/maintenance/`)

**Purpose:** Repeatable maintenance operations that run multiple times (not just
once).

**Scripts:**

- Named format: `##-Descriptive-Name.php`
- No completion tracking in database (can run repeatedly)

**Access:**

- Via tab-maintenance.php interface (recommended)
- Direct URL access via numbered filenames
- `.htaccess` prevents directory listing and blocks non-PHP files
- Requires UserSpice authentication

**Features:**

- Can be run multiple times without completion tracking
- Suitable for periodic cleanup, optimization, and sync operations
- Same error handling and logging as fix scripts

### New Modal Components (v2.20.0)

Two reusable modal components for admin operations:

**`confirmation-modal.php`**

- Asks user to confirm destructive operations (delete, reset, etc.)
- Displays warning message and requires explicit confirmation
- Returns confirmation status to calling code

**`input-modal.php`**

- Prompts user for input (e.g., backup name, migration parameters)
- Validates input before submitting
- Returns input value to calling code

### Account Cleanup and Deletion Archive (v2.25.7)

The Account Cleanup tab manages inactive user account archival and restoration:

**Purpose**: GDPR-compliant user account deletion with restore capability for administrative recovery.

**Features**:

- Identifies unverified and verified ownerless accounts past a configurable inactivity threshold
- Archives account data to `deleted_accounts_archive` table before deletion
- Supports selective restore of archived accounts
- Preserves email, profile, and join date for audit/restore purposes
- **Intentionally excludes** password hash for security (cannot restore auth capability without user re-verification)

**Database Table**: `deleted_accounts_archive` — stores `original_user_id`, deletion timestamp, admin user, deletion type, archived profile fields, and restoration details

**Created by**: Fix script `25-Create-Deleted-Accounts-Archive.php` (idempotent)

---

## Navigation Architecture (v2.18.2)

Navigation has been converted from database-driven to file-based configuration.

### File-Based Navigation

**Location:** `/usersc/templates/customizer/file_nav_custom.php`

This file defines the main navigation structure and is included by the Customizer
template. It is the only project-tracked file in the `customizer/` directory.

### Top-Level Menu Items (6 items)

1. **List Cars** — Public car listing
   - `app/cars/index.php`

2. **Statistics** — Registry statistics
   - `app/reports/statistics.php`

3. **Reference** (dropdown) — Technical reference with 5 sub-items
   - Reference Library (`docs/reference/index.php`)
   - Identification Guide (`docs/reference/identification-guide.php`)
   - Chassis Validation (`docs/reference/chassis-validation.php`)
   - Production Records (`app/cars/factory.php`)
   - Paint Colors (`docs/reference/paint-colors.php`)

4. **Car Stories** — Car history narratives
   - `docs/car-stories.php`

5. **Guides** — User how-to documentation
   - `docs/guides/index.php`

6. **Account Dropdown** (when logged in)
   - Account page (`usersc/account.php`) [full-page override since v2.25.1]
   - Feedback (`app/contact/index.php`)
   - Logout (`users/logout.php`)

### Navigation Changes from Previous Version

- **Removed:** "Home" link (logo links to home)
- **Renamed:** "Technical Resources" → "Reference" dropdown
- **Renamed:** "FAQ" → "Guides"
- **Moved:** "Feedback" → Account dropdown (was top-level)
- **Renamed:** "Factory Data" → "Production Records" (in Reference dropdown)
- **Consolidated:** 9 items reduced to 6 items

---

## Database Architecture

### Schema Overview

The system uses MySQL 8.0+ with comprehensive schema for car registry, owner
management, transaction tracking, and audit logs.

**Core Tables:**

- **`cars`** — Vehicle records with denormalized owner info for performance; `cars.user_id` is the single authoritative source for ownership (v2.26.2+); `year` column is `SMALLINT UNSIGNED NULL` (v2.26.2+)
- **`cars_hist`** — Audit trail of all car table modifications via trigger
- **`car_transfer_requests`** — Pending and completed ownership transfers
- **`users`** — UserSpice authentication (3rd-party framework)
- **`notifications`** — User notification queue (WebSocket support)
- **`settings`** — Application configuration (33+ custom columns); charset migrated to utf8mb4 (v2.26.2+)
- **`contact_form_submissions`** — Feedback and contact form data
- **`email_log`** — Email transmission log for Brevo integration
- **`fix_script_runs`** — Tracks completion of one-time fix scripts; charset migrated to utf8mb4 (v2.26.2+)
- **`logs`** — Application event log; engine changed from MyISAM to InnoDB (v2.26.2+)
- **`phinxlog`** [NEW v2.26.2] — Phinx database migration tracking (formal migration runner)

**Audit Trail:** Automatic capture via database triggers on cars table. See
`docs/development/DATABASE.md` for complete schema.

**Entity Relationship Diagram:**

```mermaid
erDiagram
    cars {
        int id PK
        int user_id FK
        string chassis
        smallint_unsigned year
        string series
        string variant
        string type
        string color
        string image
        datetime ctime
        datetime mtime
    }
    users {
        int id PK
        string username
        string email
        string password
    }
    profiles {
        int id PK
        int user_id FK
        string fname
        string lname
        string city
        string state
        string country
        float lat
        float lon
        string website
    }
    cars_hist {
        int id PK
        int car_id FK
        string action
        datetime changed_at
    }
    car_transfer_requests {
        int id PK
        int existing_car_id FK
        int requested_by_user_id FK
        int created_by FK
        string status
        datetime request_date
        datetime completed_date
    }
    notifications {
        int id PK
        int user_id FK
        string message
        tinyint is_read
        datetime created_at
    }
    fix_script_runs {
        int id PK
        string script_name
        datetime run_at
        tinyint success
    }
    phinxlog {
        int id PK
        string version
        datetime execution_time
    }
    users ||--o| profiles : "has profile"
    users ||--o{ cars : "owns"
    cars ||--o{ cars_hist : "audited by"
    cars ||--o{ car_transfer_requests : "transfer target"
    users ||--o{ car_transfer_requests : "requested_by or created_by"
    users ||--o{ notifications : "receives"
```

### Database Migrations

**Phinx Integration (v2.26.2+):** Formal migration runner with:

- Migrations stored in `database/migrations/`
- Migration status tracked in `phinxlog` table
- CLI commands: `composer migrate`, `composer migrate:status`, `composer migrate:dry-run`, `composer migrate:rollback`
- Post-receive deployment hook auto-runs `phinx migrate` on each push
- See `docs/development/DATABASE.md` for migration procedures

### Performance Optimization

**Data Denormalization:** Owner information (name, email, etc.) is cached in the
cars table to avoid expensive joins. The denormalized data is kept in sync via
trigger on owner updates.

**Caching:** LocationService implements 5-minute server-side caching for
OpenStreetMap API responses.

---

## Key User Flows

### Car Registration Sequence

```mermaid
sequenceDiagram
    actor Owner
    participant Browser
    participant edit.php as app/cars/edit.php
    participant action as app/api/cars/save.php
    participant DB as MySQL

    Owner->>Browser: Navigate to Add Car
    Browser->>edit.php: GET (authenticated)
    edit.php->>DB: Load year/model options
    DB-->>edit.php: Options data
    edit.php-->>Browser: Render form

    Owner->>Browser: Fill form, upload photos
    Browser->>action: POST via ElanRegistryAPI
    action->>action: Validate CSRF token
    action->>action: CarValidator::validate()
    action->>DB: INSERT INTO cars
    DB-->>action: New car ID
    action->>DB: INSERT INTO car_user
    action-->>Browser: ApiResponse {success, car_id}
    Browser-->>Owner: Redirect to car details
```

---

## Security Architecture

The system employs **defense in depth** with multiple overlapping security layers:

### Authentication & Sessions

**User Authentication Flow:**

```mermaid
flowchart TD
    A[Request arrives] --> B{securePage called?}
    B -- No --> C[Public page — render directly]
    B -- Yes --> D{User session valid?}
    D -- No --> E[Redirect to login]
    E --> F[UserSpice login.php]
    F --> G{Credentials valid?}
    G -- No --> H[Show error, retry]
    G -- Yes --> I[Create session]
    I --> J[Redirect back to page]
    D -- Yes --> K{Admin page?}
    K -- No --> L[Render page]
    K -- Yes --> M{checkMenu permission?}
    M -- No --> N[403 / die]
    M -- Yes --> L
```

**Details:**

- **Authentication & Sessions**
  - UserSpice 6 framework handles user authentication
  - Session-based with secure cookie flags
  - Password hashing via PHP's `password_*` functions

- **Authorization**
  - `securePage($php_self)` check on protected pages
  - Role-based menu visibility (admin, users, public)
  - Admin panel requires `checkMenu(2, $userId)` permission
  - Admin scripts require UserSpice authentication via `.htaccess`

- **Input Validation & Encoding** (v2.23.0+)
  - All user input validated and sanitized
  - Prepared statements for all SQL queries
  - White-list input validation where possible
  - **Encode-at-output pattern**: text fields stored raw via
    `ElanRegistry\Input::raw()` and escaped with
    `htmlspecialchars($v, ENT_QUOTES, 'UTF-8')` at the render layer only.
    Never use UserSpice's `\Input::get()` for values destined for storage —
    it applies `htmlspecialchars()` before returning, which causes
    double-encoding on display. See
    `docs/development/CODING_STANDARDS.md` for field coverage.

- **CSRF Protection**
  - CSRF tokens on all forms
  - Token validation via UserSpice framework
  - Token generation in both main admin pages
  - Fix scripts require POST + CSRF token to execute (as of v2.25.0)

- **Security Headers**
  - Content Security Policy (CSP) with per-request nonce for scripts (v2.27.0+)
    - `script-src 'self' 'nonce-{random}'` instead of `unsafe-inline` to prevent inline script injection
    - Nonce generated via `$userspice_nonce = base64_encode(random_bytes(16))` on every request
  - HSTS for HTTPS enforcement
  - X-Frame-Options to prevent clickjacking
  - X-Content-Type-Options: nosniff
  - See `docs/development/adr/ADR-007-Content-Security-Policy.md`

- **HTTPS & CDN**
  - Cloudflare edge caching with automatic HTTPS
  - Server certificate management via Let's Encrypt
  - Global CDN distribution (US, EU, AU)

- **Directory Protection**
  - `.htaccess` rules prevent direct file browsing
  - Admin scripts require authentication
  - `/docs/assets/` protected from directory listing
  - Environment files protected from access

- **Audit Logging**
  - Application-level logging via LogCategories constants (90+ categories)
  - Database-level audit via triggers on sensitive tables
  - Email transmission logged for compliance
  - Admin script runs logged in `fix_script_runs` table

---

## Key Integration Points

### Request & Response Data Flow

**Typical PHP Read Path:**

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant PHP as PHP Page
    participant US as UserSpice Framework
    participant DB as MySQL
    participant CF as Cloudflare CDN

    User->>CF: HTTP GET request
    CF-->>Browser: Cached response (if hit)
    CF->>PHP: Forward (if miss)
    PHP->>US: require init.php
    US->>DB: Validate session
    DB-->>US: Session data
    PHP->>PHP: securePage() check
    PHP->>DB: Query data
    DB-->>PHP: Result set
    PHP->>PHP: Render HTML (htmlspecialchars at output)
    PHP-->>CF: HTML response
    CF-->>Browser: HTML response (cache for next request)
```

### Page Security

All protected pages require the `securePage()` check:

```php
<?php
securePage($php_self);  // Redirect if not authenticated
// Page code continues...
```

**Note:** For admin pages, additional permission check is needed:

```php
if (!checkMenu(2, $user->data()->id)) {
    die('Admin access required');
}
```

See [UserSpice Integration
Guide](https://github.com/elan-registry/registry/wiki/Customization-and-Integration-Patterns)
for details.

### Adding New PHP Directories

Only add a directory to the `$path` array in `/z_us_root.php` when it contains
files that call `securePage()`. Pure API endpoints, action handlers, and view
partials that do **not** call `securePage()` are **not** added.

```php
// Current $path after v2.25.3 (abridged):
$path = [
    '',
    'users/', 'usersc/', 'app/', 'app/cars/',
    'app/contact/',
    'app/api/contact/',    // ← in $path because send-*.php call securePage()
    // app/api/cars/, app/api/shared/, app/api/admin/ are NOT here
    'app/reports/', 'app/admin/', 'app/admin/includes/',
    'app/admin/includes/system/', 'app/admin/scripts/fix/',
    'app/admin/scripts/maintenance/', 'app/admin/verify/',
    'docs/', 'docs/guides/', 'docs/reference/', 'docs/stories/',
    // ...story subdirs
];
```

New pages that call `securePage()` → add their directory to `$path`. New API
endpoints that only check `isLoggedIn()` or a permission level directly → do
**not** add to `$path`.

### Database Operations

Use prepared statements for all queries. See `docs/development/DATABASE.md` for
schema details and `docs/development/CLASSES.md` for ORM patterns.

**Example:**

```php
$stmt = $this->pdo->prepare("SELECT * FROM cars WHERE id = ?");
$stmt->execute([$carId]);
$car = $stmt->fetch();
```

### Deployment and Automation

**Post-Receive Deployment Hook (v2.26.2+):**

A single unified hook script at `scripts/server-hooks/post-receive` automatically:

1. Runs `composer install` to install/update PHP dependencies
2. Runs `phinx migrate` to apply pending database migrations
3. Self-configures for both test and production environments

**Benefits:**

- No manual deployment steps required on the server
- Database migrations run automatically on every push
- Consistent behavior across all deployments
- Reduced risk of out-of-sync database and code

See `docs/development/DEPLOYMENT.md` for complete deployment procedures.

### Email Integration

Email is handled by Brevo plugin with UserSpice `sendMail()` function. See
`docs/development/EMAIL_SYSTEM.md` for configuration and template setup.

### External Services

The system integrates with:

- **Cloudflare** — CDN and edge caching
- **OpenStreetMap / Nominatim** — Location geocoding with client caching
- **VersaTiles** (`tiles.versatiles.org`) — Map tile server for self-hosted MapLibre GL JS; no API key required
- **reCAPTCHA** — Contact form protection
- **Brevo** — Transactional email service

All external service credentials stored in database settings (`$settings` global)
and configurable via admin panel without code deployment.

---

## Template Architecture

### Active Template

**Location:** `/usersc/templates/customizer/` (upstream Customizer template) with
`elanregistry` child theme

**Framework:** Bootstrap 5.3.3

**Dependencies:**

- jQuery (required by UserSpice 6, cannot be removed; loaded via
  `users/js/jquery.php`)
- Bootstrap 5.3.3 CSS/JS (loaded by Customizer `header.php`; self-hosted in
  `usersc/css/` and `usersc/js/`)
- Font Awesome icons (self-hosted in `usersc/css/`)
- DataTables (self-hosted in `usersc/js/` and `usersc/css/`)
- Flatpickr date picker (self-hosted in `usersc/js/` and `usersc/css/`)
- FilePond 4.x + plugins (self-hosted in `usersc/js/` and `usersc/css/`)
- Chart.js (self-hosted in `usersc/js/`)
- MapLibre GL JS 4.7.1 (self-hosted in `usersc/js/` and `usersc/css/`; map style JSON at `usersc/js/versatiles-colorful.json`)

**Template Customization Rule:** `usersc/templates/customizer/` is gitignored
upstream. The **only** project-tracked file in this directory is
`file_nav_custom.php`. To add header/nav content, edit that file. To inject
footer content, use `usersc/includes/footer.php`.

**Custom CSS Classes:**

- `.er-badge-yellow` — High-contrast badge using `--er-accent` (Lotus Yellow #fff200) with `--er-on-accent` text; used for NEW car badges and other accent CTAs.

### Self-Hosted Frontend Libraries (v2.19.0+)

All third-party JS/CSS libraries are source-controlled and versioned in:

- `usersc/js/` — Third-party JavaScript
- `usersc/css/` — Third-party CSS

This replaces the previous database-driven CDN configuration. Benefits: Dependabot
security alerts for JS/CSS dependencies, offline-capable, version-controlled
upgrades.

### Build Pipeline (v2.19.0+)

First-party JS and CSS are minified with **esbuild** and committed to git as
`.min.js` / `.min.css` files:

```bash
npm run build       # Regenerate all minified assets
npm run lint        # ESLint for JavaScript
npm run lint:fix    # ESLint with auto-fix
```

The pre-commit hook auto-rebuilds minified files when source files change.

### Architecture Decision Records

Frontend dependency changes and CSP updates require updating ADRs:

- `docs/development/adr/ADR-015-Self-Hosted-Frontend-Libraries.md` (supersedes
  ADR-006)
- `docs/development/adr/ADR-016-File-Based-Navigation.md`
- `docs/development/adr/ADR-007-Content-Security-Policy.md`

### Homepage Showcase (v2.25.1)

The home page "Recent Additions" card cycles through up to 12 cars using `CarShowcaseService::buildShowcasePool($db)`:

- **Pool**: 6 most recently added cars with valid images + 6 random older cars, shuffled
- **NEW badge**: Cars added within 90 days OR among the 5 most recently registered (`CarShowcaseService::getNewCarIds($db)`)
- **Rotation**: `car-showcase.js` fades between slides every 5 seconds; respects `prefers-reduced-motion`
- **Controls**: Prev/Next buttons reset the auto-rotate timer

The car list page (`app/cars/index.php`) emits `NEW_CAR_IDS` as an inline JavaScript constant (populated by `getNewCarIds()`) for DataTables badge rendering.

---

## Application Classes

Key classes are documented in `docs/development/CLASSES.md`:

- **`Car`** — Car entity with properties and methods. As of v2.26.2:
  - `data()` returns `?object` (was `mixed`) for stricter typing
  - `owner()` returns `?array` (was `array|object`)
  - `find(int $carID)` now requires `int` parameter (was `?int`)
  - `findAll()` removed — use `CarRepository::findAll()` directly
  - `delete(string $reason, string $token)` requires CSRF token (v2.25.0+)
- **`Owner`** (`ElanRegistry\Owner`) — Owner profile with contact/preference data
- **`ApiResponse`** — Standardized response format for AJAX endpoints
- **`LocationService`** — OpenStreetMap integration with server-side caching and logged I/O error handling
- **`PagePermissionClassifier`** (`usersc/classes/admin/`) — Classifies pages into permission tiers (admin-only, admin+editor,
  private user, special no-perms) for the Fix Page Permissions maintenance script
- **`ElanRegistry\Input`** (v2.23.0+, `usersc/classes/Input.php`) —
  Storage-safe POST/GET reader. `Input::raw()` returns the value unmodified,
  bypassing UserSpice's `htmlspecialchars()` pre-encoding so text fields
  reach the database raw and can be escaped at output. Mandatory for any
  field destined for storage.
- **Class Autoloading** (v2.26.2+) — `class.autoloader.php` removed. All autoloading now handled by Composer PSR-4 via `vendor/autoload.php`. Custom classes under `ElanRegistry\` namespace auto-load from `usersc/classes/`.
- **`CarValidator`** — Validates car form input; includes `chassis_override` field validation (coerces to 0 or 1 integer)
- **`CarVerificationManager`** — Handles `markVerified()` and `markSold()` with overflow-date rejection
- **`LogCategories`** — Logging category constants
- **`OwnerView`** (v2.25.1, `usersc/classes/OwnerView.php`) — Static utility class
  consolidating all owner display HTML. Methods: `displayName()`, `qualityBadgeClass()`,
  `displayQualityBadge()`, `displayQualityProgressBar()`, `displayLocation()`,
  `displayContactInfo()`, `displayMissingFields()`. Replaces ~200 lines of duplicated inline
  HTML across 8 templates.
- **`CarShowcaseService`** (v2.25.1, `usersc/classes/Car/CarShowcaseService.php`) — Builds
  the cycling homepage showcase pool. `getNewCarIds($db)` returns IDs of cars added within
  90 days or among the 5 most recently registered. `buildShowcasePool($db)` returns a
  shuffled array of up to 12 cars (6 recent + 6 random) with valid images, each tagged
  `is_new`.
- **`CarRepository`** (v2.26.2+) — Data access layer with refined methods:
  - `insertCar(array $fields): bool` replaces generic `insert(string $table, ...)`
  - `updateCar(int $carId, array $fields): bool` replaces generic `update(string $table, ...)`
  - All car-specific database operations centralized in this class
  - Supports nested transactions via `$transactionOwner` flag (v2.25.7+)
- **`TransferStatus`** (v2.26.2+) — PHP 8.1 backed enum for ownership transfer status:
  - Cases: `pending`, `approved`, `denied`, `cancelled`
  - Replaces bare string constants and `TERMINAL_STATUSES` array
  - `isTerminal(): bool` method replaces array checks
- **`CarView`** (`usersc/classes/CarView.php`) — Car photo carousel and display.
  `displayCarousel($car, ?int $instanceId)` renders a Bootstrap carousel or single image;
  `$instanceId` scopes carousel IDs to prevent DOM collisions when multiple cars appear on
  one page (e.g., the account page).
- **`TransferEmailService`** (v2.25.3, `usersc/classes/Transfer/TransferEmailService.php`) —
  Encapsulates all ownership transfer email notifications (request received, approved,
  rejected, admin copy). Accepts injectable DB and mailer dependencies so the notification
  logic is unit-testable without a live database or email server.

---

## Server Environment Globals

**Available Since:** v2.13.0

Validated server environment globals are initialized in
`usersc/includes/server_globals.php` and available on every page after `init.php`:

```php
$scheme         // http or https
$is_https       // boolean
$host          // Domain name
$method        // GET, POST, etc.
$request_uri   // Full request URI
$current_url   // Complete current URL
$current_origin // Scheme + host
$php_self      // Current PHP file
$remote_addr   // Client IP
$referer       // HTTP Referer header
$user_agent    // Client User-Agent
```

**IMPORTANT:** Never use raw `$_SERVER` directly. Use these validated globals
instead. See `docs/development/PAGE_LOADING_FLOW.md` for usage examples.

---

## Frontend API Client

The `ElanRegistryAPI` client (v2.12.0+) is the standard for all AJAX endpoints.

**Available Globally:** Via `footer.php` as `ElanRegistryAPI`

**Response Format:**

```json
{
  "success": true/false,
  "message": "Status or error message",
  "data": { /* Additional data */ }
}
```

See `docs/development/ERROR_HANDLING.md` for:

- ElanRegistryAPI usage examples
- Migration guide from `jQuery.ajax()`
- Error handling patterns

---

## Testing

### PHP Testing (PHPUnit 12)

```bash
composer test:quick     # Unit tests only (~30s)
composer test:medium    # Unit + Integration (~2min)
composer test:full      # All PHP tests
composer test:coverage  # Coverage report
```

### Build & Code Quality

```bash
npm run build           # Minify all first-party JS/CSS (esbuild)
composer check:php      # PHP standards + PHPStan
composer check          # Full: PHP standards + PHPStan + ESLint
npm run lint            # ESLint for JavaScript
npm run lint:fix        # ESLint with auto-fix
```

### End-to-End Testing

**Local (MAMP at localhost:9999):**

```bash
npm run playwright:install      # Install browsers
npm run playwright:test         # All tests
npm run playwright:security     # Security checks
npm run playwright:maps         # Maps & charts
npm run playwright:csp          # CSP validation
npm run playwright:bs5          # Bootstrap 5 JS API regression tests
```

**Against Deployed:**

```bash
npm run test:e2e                # elanregistry.org
npm run test:e2e:test           # test.elanregistry.org
```

---

## Development Requirements

**PHP:** 8.2+ with `declare(strict_types=1)` required for all new files

**Type Hints:** Complete parameter and return type hints required

**Documentation:** PHPDoc blocks for all public methods

See `docs/development/CODING_STANDARDS.md` for complete standards.

---

## Quick Reference

**Key Documentation Files:**

| Document | Purpose |
| -------- | ------- |
| `CLAUDE.md` | AI assistant guidance and quick reference |
| `docs/development/CODING_STANDARDS.md` | Code quality requirements |
| `docs/development/DATABASE.md` | Schema and queries |
| `docs/development/CLASSES.md` | Application classes |
| `docs/development/ERROR_HANDLING.md` | Error patterns and AJAX |
| `docs/development/QUICK_REFERENCE.md` | Common tasks lookup |
| `docs/development/DEPLOYMENT.md` | Production procedures |
| `docs/development/ENVIRONMENT.md` | Setup and configuration |
| `docs/development/USERSPICE_FUNCTIONS.md` | UserSpice API reference |

**GitHub Resources:**

- [Architecture Guide](https://github.com/elan-registry/registry/wiki)
- [UserSpice Integration
  Guide](https://github.com/elan-registry/registry/wiki/Customization-and-Integration-Patterns)
- [Development Workflow](https://github.com/elan-registry/registry/wiki/Development-Workflow)

---

## Version History

| Version | Date | Changes |
| ------- | ---- | ------- |
| 2.26.2 | 2026-07-11 | Database: `car_user` and `car_user_hist` tables dropped — `cars.user_id` is now the single authoritative source for ownership; `cars.year` type changed from `VARCHAR(4)` to `SMALLINT UNSIGNED NULL`; Phinx migration infrastructure added (`database/migrations/`, `phinxlog` table, `composer migrate` commands); Deployment automation: single `scripts/server-hooks/post-receive` hook auto-runs `composer install` and `phinx migrate`; Class updates: `Car::data()` returns `?object` (was `mixed`), `Car::owner()` returns `?array` (was `array\|object`), `Car::find()` requires `int` (was `?int`), `Car::findAll()` removed, `CarRepository::insertCar()/updateCar()` methods added; `TransferStatus` enum added (`pending`, `approved`, `denied`, `cancelled`); `getUserWithProfile()` removed — use `(new Owner($userId))->data()` instead |
| 2.25.3 | 2026-07-01 | App/ directory reorganization Phase 1: all AJAX/JSON endpoints consolidated into `app/api/` (cars/, contact/, shared/, admin/); car page partials moved to `app/views/cars/`; app-domain email templates moved to `app/views/email/`; legacy `app/action/`, `app/cars/actions/`, `app/reports/api/` directories removed; contact form handlers rewritten as Pattern A JSON endpoints with inline success/error feedback; `TransferEmailService` class extracted with injectable dependencies; admin pages renamed (index.php, maintenance.php, design-system.php); design-system.php added to admin nav; admin settings migrated to `ElanRegistryAPI` + new `app/api/admin/process-settings.php` endpoint; car deletion and merge paths routed through `CarAdministrationService` and `CarRepository` |
| 2.25.2 | 2026-06-29 | Security & correctness: rate limiting on owner-contact, feedback, and transfer endpoints (5/hr user, 10/hr IP); explicit `isLoggedIn()` guard on car-edit AJAX endpoint; GET fallback removed from schema-operations.php; `updateLocation()` DB WHERE form fixed; website URL validation no longer silently strips characters; quality score calculation centralized in `ElanRegistryOwner`; `load-owner-info.php` and `load-owner-profile.php` return correct HTTP 400/404 status codes |
| 2.25.1 | 2026-06-28 | UI/UX improvements: cycling "Recent Additions" showcase on home page (fade carousel, NEW badges, prev/next navigation, 5s rotation, respects prefers-reduced-motion); NEW badge on recently added cars in car list (within 90 days or top 5 most recent); `OwnerView` class consolidates owner presentation across 8 templates (~200 lines eliminated); shared car detail partials (`_vehicle_info_card`, `_factory_data_card`, `car_hero_actions`; ~240 lines eliminated); full-page account override (`usersc/account.php` replaces hook pair); consistent Bootstrap inline validation on website URL field; admin chassis override indicator + filter; Playwright test suite restored (118 tests pass) |
| 2.25.0 | 2026-06-25 | Security & data integrity: IDOR ownership checks on contact and car-edit endpoints; sender impersonation fix; car website server-side scheme validation; fix-script CSRF hardening; `Car::delete()` CSRF token now required; `chassis_override` column on `cars`/`cars_hist`; `car_user` audit triggers and indexes; overflow-date rejection in `markSold()`; duplicate `cars_hist` row on deletion removed |
| 2.24.1 | 2026-06-23 | Guide rendering hotfix: replaced `league/commonmark` runtime rendering with static PHP pages; `guide-viewer.php` deleted; Transfer FAQ (`docs/guides/car-transfer-faq.php`) is the sole survivor; `MarkdownRenderer`, `DocumentConfig`, `DocumentationException` classes removed; `docs/admin/` section removed; `document-content.css` added for scoped guide typography |
| 2.24.0 | 2026-06-22 | UX improvements: factory records context paragraph, paint colors page (larger swatches, filter tabs), statistics timeline charts moved above fold, add/edit car form UX fixes (native date pickers, premature validation icons), identification guide two-column card layout |
| 2.23.0 | 2026-05-11 | Encode-at-output reform: `ElanRegistry\Input::raw()` added in `usersc/classes/Input.php` for storage-safe input; double-encoding fixed across car, owner, and user/profile text fields, outbound emails, and templates; one-time migration script `03-Decode-All-HTML-Encoded-Fields.php` decodes legacy encoded data in `cars`, `users`, `profiles`; encode-at-output regression suite added |
| 2.22.0 | 2026-05-06 | Google Maps replaced with self-hosted MapLibre GL JS 4.7.1 + VersaTiles Colorful; Google Geocoding API code removed (LocationGeocoder.php deleted); elan_google_maps_key and elan_google_geo_key settings dropped; Google domains removed from CSP |
| 2.20.0 | 2026-05-01 | Admin panel split: manage-consolidated.php (car/owner mgmt) + manage-maintenance.php (system health/backups/settings); FIX scripts restructured to app/admin/scripts/fix/ (one-time) + app/admin/scripts/maintenance/ (repeatable); new tabs: tab-health.php, tab-maintenance.php; new modals: confirmation-modal.php, input-modal.php; fix_script_runs table |
| 2.19.0 | 2026-04-29 | Bootstrap 5.3.3 Customizer template; self-hosted frontend libraries; esbuild build pipeline; FilePond replaces Dropzone; `edit.php` → `form.php`; PHPUnit 12 |
| 2.18.2 | 2026-04-26 | Documentation reorganization: guides/reference/admin/stories split, file-based navigation |
| 2.18.0+ | 2026-03-20+ | Server environment globals, improved AJAX patterns, CSP refinements |
| Earlier | — | Previous architecture versions |
