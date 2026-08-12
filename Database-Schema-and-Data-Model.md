# Database Schema and Data Model

> **Last Updated**: 2026-07-13 | **Applies to**: v2.26.2+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.
>
> Diagrams added: Audit Trail Flow, Transfer Subsystem ER Diagram

## Database Architecture

### Core Tables

| Table | Purpose |
| --- | --- |
| `users` | User accounts (from UserSpice) |
| `profiles` | Extended user data (location, website, bio) — enhanced with 6 geographic fields |
| `cars` | Vehicle registry records — primary table with denormalized owner data; `cars.user_id` is the single authoritative source for car ownership (v2.26.2+) |
| `cars_hist` | Car audit trail (INSERT/UPDATE/DELETE tracked via triggers) |
| `car_transfer_requests` | Pending ownership transfers with full data snapshot |
| `car_models` | Lotus Elan model definitions and year ranges (reference data) |
| `elan_factory_info` | Lotus factory specifications (9,762 production records) |
| `country` | Country reference data (249 entries) |
| `deleted_accounts_archive` | GDPR-compliant account deletion archive with restore capability (v2.25.7) |
| `fix_script_runs` | Migration and maintenance script tracking; charset migrated to utf8mb4 (v2.26.2+) |
| `logs` | Application event log; engine changed from MyISAM to InnoDB (v2.26.2+) |
| `settings` | Application configuration — enhanced with 33 Elan Registry columns |
| `audit` | Security audit log (UserSpice) |
| `us_menus` / `menus` | Navigation menus |
| `us_menu_items` / `menus_groups` | Menu items and permission associations |

### Table Details

#### `cars` — Primary Vehicle Registry

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | int(10) unsigned, PK, auto-increment | Primary key |
| `ctime` | timestamp | Creation timestamp |
| `mtime` | timestamp | Last modified (auto-updated) |
| `vericode` | varchar(32) | Verification code |
| `last_verified` | timestamp | Last verification date |
| `model` | varchar(30) | Model composite key — pipe-separated format: `SERIES\|VARIANT\|TYPE` (e.g., `S1\|Roadster\|26`) |
| `series` | varchar(12) | Series (S1, S2, S3, S4, +2, Sprint) |
| `variant` | varchar(15) | Body style (Roadster, FHC, DHC, Federal, Race) |
| `year` | SMALLINT UNSIGNED NULL | Production year; changed from VARCHAR(4) in v2.26.2 |
| `type` | char(3) | Type code (26, 36, 45, 50, 26R) |
| `chassis` | varchar(15) | Chassis number (indexed) |
| `color` | varchar(25) | Body color |
| `engine` | varchar(15) | Engine number |
| `purchasedate` | date | Purchase date |
| `solddate` | date | Sold date |
| `comments` | mediumtext | Owner comments |
| `image` | mediumtext | JSON-encoded image array |
| `user_id` | int(11) | FK to users.id (primary owner) |
| `email` | varchar(155) | **Denormalized**: owner email |
| `fname` | varchar(155) | **Denormalized**: owner first name |
| `lname` | varchar(155) | **Denormalized**: owner last name |
| `join_date` | datetime | **Denormalized**: owner join date |
| `city` | varchar(100) | **Denormalized**: owner city (indexed) |
| `state` | varchar(100) | **Denormalized**: owner state (indexed) |
| `country` | varchar(100) | **Denormalized**: owner country (indexed) |
| `lat` | float | **Denormalized**: latitude |
| `lon` | float | **Denormalized**: longitude |
| `website` | varchar(100) | **Denormalized**: owner website |

**Indexes**: `chassis`, `year`, `series`, `city`, `state`, `country`

#### `cars_hist` — Audit Trail

Mirrors all `cars` columns plus:

| Column | Type | Purpose |
| --- | --- | --- |
| `operation` | varchar(32) | INSERT, UPDATE, or DELETE |
| `car_id` | int(11) unsigned | References original car |
| `timestamp` | timestamp | When the change was recorded |

**Indexes**: `car_id`, `timestamp`

#### `car_transfer_requests` — Ownership Transfer Workflow

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | int(10) unsigned, PK | Primary key |
| `existing_car_id` | int(10) unsigned | Car being claimed |
| `requested_by_user_id` | INT UNSIGNED, FK | User requesting transfer (corrected in v2.25.7) |
| `request_date` | timestamp | When request was made |
| `status` | enum | `pending`, `approved`, `completed`, `denied`, `expired` |
| `security_token` | varchar(64), unique | SHA256 security token |
| `expires_at` | timestamp | 30-day expiration |
| `admin_notes` | text | Administrator notes |
| `current_owner_response_date` | timestamp | When owner responded |
| `completed_date` | timestamp | When transfer completed |
| `denial_reason` | text | Reason for denial |
| `submitted_*` (15 columns) | various | Complete data snapshot at time of request |
| `created_by` | INT UNSIGNED, FK | User who created the request (corrected in v2.25.7) |
| `modified_date` | timestamp | Last modification |

**FK Column Type Fix (v2.25.7)**: Migration script `11-Fix-Car-Transfer-Requests-Column-Types.php` corrected `requested_by_user_id` and `created_by` from `int(11)` to `INT UNSIGNED` to match `users.id` type.

**Indexes**: `existing_car_id`, `requested_by_user_id`, `status`, `request_date`, `expires_at`,
`submitted_chassis`, `submitted_type`, composite indexes for common queries

#### `car_models` — Model Reference Data

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | int(10) unsigned, PK | Primary key |
| `year_available_from` | int(11) | First production year |
| `year_available_to` | int(11) | Last production year |
| `display_name` | varchar(100) | Full display name |
| `human_readable_short` | varchar(50) | Short name |
| `series` | varchar(15) | Series designation |
| `variant` | varchar(20) | Body style |
| `type_code` | char(3) | Type code (26, 36, 45, 50, 26R) |
| `model_value` | varchar(50), unique | Composite key — pipe-separated: `SERIES\|VARIANT\|TYPE` |
| `series_normalized` | varchar(15), GENERATED | Normalized series (strips SE/Race suffixes) |

**Constraints**: Year bounds 1963-1974, type_code must be in (26, 36, 45, 50, 26R)

#### `elan_factory_info` — Factory Production Data

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | int(11), PK | Primary key |
| `year` | varchar(4) | Production year |
| `month` | varchar(2) | Production month |
| `batch` | varchar(4) | Batch number |
| `type` | varchar(2) | Type code |
| `serial` | varchar(5) | Serial number |
| `suffix` | varchar(1) | Post-1970 suffix |
| `engineletter` | varchar(3) | Engine letter code |
| `enginenumber` | varchar(10) | Engine number |
| `gearbox` | varchar(1) | Gearbox type |
| `color` | varchar(256) | Factory color |
| `builddate` | date | Build/Invoice/Registration date |
| `note` | mediumtext | Production notes |

**Records**: 9,762 entries, populated via `ElanFactoryInfoSeed`
(`database/seeds/ElanFactoryInfoSeed.php`, sourced from
`database/seeds/data/elan_factory_info.csv`) — not part of the default
provisioning run; see the seed's own docblock for how to run it explicitly.

#### `deleted_accounts_archive` — Deleted Account Archive (v2.25.7)

GDPR-compliant archival table for deleted user accounts with restore capability.

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | int(10) unsigned, PK | Archive record ID |
| `original_user_id` | int(10) unsigned | Original user ID (for reference) |
| `deleted_at` | timestamp | When account was deleted (DEFAULT CURRENT_TIMESTAMP) |
| `deleted_by` | int(10) unsigned | Admin user who deleted the account |
| `deletion_type` | varchar(50) | Type of deletion (e.g., 'user_request', 'inactivity') |
| `email` | varchar(255) | Archived email address |
| `fname` | varchar(255) | Archived first name |
| `lname` | varchar(255) | Archived last name |
| `join_date` | timestamp | Original account creation date |
| `last_login` | timestamp | Last login before deletion |
| `city` | varchar(100) | Archived city |
| `state` | varchar(100) | Archived state |
| `country` | varchar(100) | Archived country |
| `bio` | text | Archived biography |
| `website` | varchar(255) | Archived website URL |
| `restored_at` | timestamp | When account was restored (NULL if not restored) |
| `restored_by` | int(10) unsigned | Admin who restored the account (NULL if not restored) |

**Purpose**: Preserves user data for GDPR compliance (right to erasure) while allowing account restoration. Password hash is intentionally **NOT** stored for security.

**Created by**: Fix script `25-Create-Deleted-Accounts-Archive.php` (idempotent)

**Used by**: Account Cleanup admin tab on `app/admin/index.php` — finds unverified/verified ownerless accounts past a configurable inactivity threshold, archives them, and optionally supports restore.

#### `profiles` — Enhanced User Profiles

UserSpice core fields plus Elan Registry additions:

| Added Column | Type | Purpose |
| --- | --- | --- |
| `city` | varchar(100) | Owner city |
| `state` | varchar(100) | Owner state/province |
| `country` | varchar(100) | Owner country |
| `lat` | float | Latitude coordinate |
| `lon` | float | Longitude coordinate |
| `website` | varchar(100) | Owner website URL |

#### `phinxlog` — Phinx Migration Tracking

Phinx's own tracking table. Stores one row per applied migration. Created and maintained automatically by Phinx — do not modify manually.

| Column | Type | Description |
| --- | --- | --- |
| `version` | `bigint` | Migration version (the `YYYYMMDDHHMMSS` timestamp prefix) |
| `migration_name` | `varchar(100)` | Migration class name |
| `start_time` | `timestamp` | When the migration started |
| `end_time` | `timestamp` | When the migration completed |
| `breakpoint` | `tinyint(1)` | Rollback breakpoint flag |

#### `settings` — Application Configuration

33 custom columns added to UserSpice settings table:

- **CDN URLs**: `elan_jquery_cdn`, `elan_bootstrap_js_cdn`, `elan_bootstrap_css_cdn`,
  `elan_popper_cdn`, `elan_fontawesome_cdn`, `elan_bootswatch_cdn`, `elan_datatables_js_cdn`,
  `elan_datatables_css_cdn`, `elan_datepicker_js_cdn`, `elan_datepicker_css_cdn`,
  `elan_jquery_ui_cdn`, `elan_dropzone_js_cdn`, `elan_dropzone_css_cdn`, `elan_chartjs_cdn`,
  `us_css1`, `us_css2`, `us_css3`
- **Image Settings**: `elan_image_dir`, `elan_image_max`, `elan_image_upload_max_size`, `elan_image_display_max_size`, `elan_image_thumbnail_sizes`
- **API Keys**: `elan_google_maps_key` (Maps JavaScript API)
- **Admin**: `elan_admin_emails`, `elan_backup_age`
- **Spam Cleanup**: `elan_spam_cleanup_enabled`, `elan_spam_cleanup_dry_run`,
  `elan_spam_inactive_days`, `elan_spam_grace_period_days`, `elan_spam_max_deletions`,
  `elan_spam_max_percentage`, `elan_spam_email_notifications`

### Data Denormalization Pattern

The `cars` table includes **cached owner data** for performance:

```text
cars table:
id              INT
chassis         VARCHAR      -- Vehicle identifier
model_name      VARCHAR      -- Model
user_id         INT          -- FK to users.id (LOOKUP)
fname           VARCHAR      -- Cached: user fname
city            VARCHAR      -- Cached: profile city
-- ... other denormalized fields
```

**Why?** Common queries often need both car data and owner data. Denormalization avoids expensive JOINs:

```php
// Fast: No JOIN needed, city already in cars table
SELECT id, chassis, city FROM cars LIMIT 10;

// vs

// Slower: Requires JOIN to profiles
SELECT c.id, c.chassis, p.city FROM cars c
JOIN users u ON c.user_id = u.id
LEFT JOIN profiles p ON u.id = p.user_id
LIMIT 10;
```

### Database Triggers

Three triggers on the `cars` table automatically maintain the audit trail in `cars_hist`:

| Trigger | Event | Behavior |
| --- | --- | --- |
| `cars_insert` | AFTER INSERT | Logs new car with operation='INSERT', captures all NEW values |
| `cars_update` | AFTER UPDATE | Logs modification with operation='UPDATE', captures OLD values. Skippable via `@disable_triggers` session variable for bulk operations |
| `cars_delete` | AFTER DELETE | Logs deletion with operation='DELETE', captures OLD values |

**Note**: The `car_user` and `car_user_hist` tables were dropped in v2.26.2. Car ownership is now tracked solely via `cars.user_id`.

```mermaid
flowchart TD
    subgraph "cars table audit — DB triggers"
        INSERT["INSERT on cars"] --> cars_insert["cars_insert trigger"]
        UPDATE["UPDATE on cars"] --> check{"@disable_triggers<br>IS NULL?"}
        DELETE["DELETE on cars"] --> cars_delete["cars_delete trigger"]

        check -- "Yes" --> cars_update["cars_update trigger"]
        check -- "No — bypass" --> skip["No audit row written"]

        cars_insert --> hist["cars_hist<br>operation = INSERT"]
        cars_update --> hist2["cars_hist<br>operation = UPDATE"]
        cars_delete --> hist3["cars_hist<br>operation = DELETE"]
    end
```

### Database Migrations (Phinx) (v2.26.2+)

Formal migration infrastructure manages schema changes with full version control:

**Location**: `database/migrations/` — numbered migration files in Phinx format

**Tracking**: `phinxlog` table records which migrations have been applied

**CLI Commands**:

- `composer migrate` — Apply pending migrations
- `composer migrate:status` — Show pending and applied migrations
- `composer migrate:dry-run` — Preview pending migrations without applying
- `composer migrate:rollback` — Roll back the most recent migration

**Deployment**: Post-receive hook (`scripts/server-hooks/post-receive`) automatically runs `phinx migrate` on every push to keep database in sync with code.

### Version History — Recent Schema Changes

**v2.26.2 Schema Changes (2026-07-11):**

- `cars.ModifiedBy` column dropped (was a varchar tracking modified-by username; replaced by trigger-based `cars_hist` audit trail)
- `car_user` and `car_user_hist` junction tables dropped (car ownership now authoritative via `cars.user_id`)
- `logs` table engine migrated from MyISAM to InnoDB for transaction consistency
- `fix_script_runs` table charset updated to `utf8mb4`

### Foreign Key Constraints

No formal foreign key constraints are enforced at the database level. All cross-table relationships are logical — enforced at the application layer:

- `cars.user_id` → `users.id` — logical ownership link; car records are preserved (reassigned to `noowner`) when a user is deleted
- `car_transfer_requests.existing_car_id` → `cars.id` — logical; cascading cleanup is handled by application code
- `car_transfer_requests.requested_by_user_id`, `created_by` → `users.id` — logical; deletion cleanup is handled by `after_user_deletion.php`

**Why no FK constraints?** The user deletion flow (`after_user_deletion.php`) performs ordered cleanup within a transaction — archiving data before removing relationships. Database-level CASCADE deletes would race with that application-level logic and risk partial deletes before archiving completes.

```mermaid
erDiagram
    car_transfer_requests ||--|| cars : "existing_car_id"
    car_transfer_requests }o--|| users : "requested_by_user_id"
    car_transfer_requests }o--|| users : "created_by"
    cars }o--|| users : "user_id (ownership)"

    car_transfer_requests {
        int_unsigned id PK
        int_unsigned existing_car_id FK
        int requested_by_user_id FK
        int created_by FK
        enum status "pending approved denied completed expired"
        varchar security_token UK
        timestamp expires_at
        timestamp request_date
        timestamp completed_date
        text admin_notes
        text denial_reason
        varchar submitted_chassis
        varchar submitted_model
    }

    cars {
        int_unsigned id PK
        int user_id FK "ownership"
        varchar chassis
        varchar model
        varchar series
        varchar variant
        smallint_unsigned year
        timestamp ctime
        timestamp mtime
    }

    users {
        int id PK
        varchar email UK
        varchar fname
        varchar lname
    }
```

### ER Diagram

```mermaid
erDiagram
    users ||--o| profiles : "has"
    users ||--o{ cars : "owns (user_id)"
    cars ||--o{ cars_hist : "audit trail"
    cars ||--o{ car_transfer_requests : "transfer target"
    users ||--o{ car_transfer_requests : "requested_by"
    users ||--o{ car_transfer_requests : "created_by"
    car_models ||--o{ cars : "model reference (logical)"
    elan_factory_info ||--o{ cars : "factory data (chassis lookup, logical)"
    country ||--o{ profiles : "dropdown reference (no FK)"

    users {
        int id PK
        varchar email UK
        varchar username
        varchar password
        varchar fname
        varchar lname
        int permissions
        datetime join_date
        datetime last_login
        tinyint email_verified
        tinyint active
    }

    profiles {
        int id PK
        int user_id FK
        text bio
        varchar city
        varchar state
        varchar country
        float lat
        float lon
        varchar website
    }

    cars {
        int id PK
        timestamp ctime
        timestamp mtime
        varchar vericode
        timestamp last_verified
        varchar model
        varchar series
        varchar variant
        smallint_unsigned year
        char type
        varchar chassis
        varchar color
        varchar engine
        date purchasedate
        date solddate
        mediumtext comments
        mediumtext image
        int user_id FK
        varchar email
        varchar fname
        varchar lname
        datetime join_date
        varchar city
        varchar state
        varchar country
        float lat
        float lon
        varchar website
    }

    cars_hist {
        int id PK
        varchar operation
        int car_id FK
        timestamp timestamp
    }

    car_transfer_requests {
        int id PK
        int existing_car_id FK
        int requested_by_user_id FK
        timestamp request_date
        enum status
        varchar security_token UK
        timestamp expires_at
        text admin_notes
        int created_by FK
    }

    car_models {
        int id PK
        int year_available_from
        int year_available_to
        varchar display_name
        varchar series
        varchar variant
        char type_code
        varchar model_value UK
        varchar series_normalized
    }

    elan_factory_info {
        int id PK
        varchar year
        varchar month
        varchar batch
        varchar type
        varchar serial
        varchar suffix
        varchar engineletter
        varchar enginenumber
        varchar gearbox
        varchar color
        date builddate
        mediumtext note
    }

    country {
        int id PK
        varchar name
    }

    fix_script_runs {
        int id PK
        varchar script_name
        timestamp completed_at
    }

    settings {
        int id PK
        mediumtext elan_google_maps_key
        mediumtext elan_jquery_cdn
        int elan_image_max
        mediumtext elan_admin_emails
    }
```

---

**See also**:
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) for how classes map to these tables |
[Key User Flows](Key-User-Flows) for end-to-end data paths

---

**Elan Registry UserSpice Integration Wiki**
[Home](Home) |
[Services](UserSpice-Services-and-Core-Concepts) |
[Architecture](Elan-Registry-Architecture-and-Database-Design) |
[Registry Installation](Registry-Installation) |
[Framework](Understanding-the-Page-Framework) |
[Security](Page-Security-and-Access-Control) |
[Patterns](Customization-and-Integration-Patterns) |
[Development](Development-Patterns) |
[Tools](Developer-Tools) |
[Quick Ref](Quick-Reference) |
[Help](Troubleshooting-Guide)

**Repository**: [Elan Registry on GitHub](https://github.com/elan-registry/registry)
**Issue**: [#566 - UserSpice Framework Documentation](https://github.com/elan-registry/registry/issues/566)
