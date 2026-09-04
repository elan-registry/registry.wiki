# Database Schema and Data Model

> **Last Updated**: 2026-08-17 | **Applies to**: v2.29.0+ | **UserSpice Version**: 6.x.x

How the registry's data is shaped, and why. This page covers the model —
the entities, how they relate, and the two patterns that explain most of the
schema's oddities.

**Column-level reference lives in the repo**, where a migration that changes a
column also changes the documentation:
**→ [DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)**

## The entities

Seven tables carry the registry's own data. UserSpice supplies `users`,
`profiles`, and its own framework tables alongside them.

| Table | Holds |
| --- | --- |
| `cars` | One row per registered car. The registry's core record. |
| `cars_hist` | Every insert, update and delete against `cars`, written by trigger. |
| `car_transfer_requests` | Ownership transfer requests and their outcome. |
| `car_models` | Reference data: which model/series/variant existed in which years. |
| `elan_factory_info` | Transcribed Lotus factory build records, matched by chassis. |
| `country` | Dropdown reference for profile locations. |
| `fix_script_runs` | Audit of admin fix/maintenance script executions. |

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
        datetime owner_last_updated
        datetime vericode_sent_at
        boolean email_bounced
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

> **Note:** `elan_image_max`, `elan_admin_emails`, and 5 related columns
> (`elan_image_dir`, `elan_image_upload_max_size`, `elan_image_display_max_size`,
> `elan_image_thumbnail_sizes`, `elan_feedback_email`) are no longer read by
> the application as of #1067 — that config moved to checked-in PHP constants
> (`usersc/includes/config.php`) and `.env`. The columns themselves still
> exist (drop deferred to #1822) but are dead weight, not a live config
> source. See [File Storage and Image Handling](File-Storage-and-Image-Handling)
> for the current constants.

## Two patterns explain most of the schema

### 1. Ownership is one column

`cars.user_id` is the single authoritative statement of who owns a car. There
is no junction table and no many-to-many sharing.

There used to be. `car_user` recorded ownership as `(userid, car_id)` rows in
parallel with `cars.user_id`, with no foreign key holding the two in agreement —
and they drifted, producing rows that disagreed about who owned what. Both it
and `car_user_hist` were dropped in v2.26.2 (issue #1162). If you find a query
or a document that joins through `car_user`, it predates that removal.

### 2. Owner data is deliberately duplicated onto `cars`

Ten columns on `cars` — `fname`, `lname`, `email`, `city`, `state`, `country`,
`lat`, `lon`, `website`, `join_date` — are copies of the owner's profile.

This is intentional. The car list and map render thousands of rows with owner
name and location; joining `users` and `profiles` on every one of those was the
performance problem the denormalization solves. See
[ADR-002](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-002-denormalized-cars-table-cached-owner-data.md).

The cost is that two places hold the same fact, so they can diverge. Three
mechanisms keep them together:

- Profile edits propagate through `Owner::syncLocationToCars()`
- Ownership transfers rewrite the cached fields as part of the transfer
- An admin re-sync tool repairs drift when it happens anyway

**Never write the cached columns directly.** Update the profile and let the sync
run; a direct write is overwritten the next time anything syncs.

## Audit trail

Changes to `cars` are recorded in `cars_hist` by database trigger, not by
application code — so the history holds even if a write bypasses the normal
path.

The trigger bodies mirror every `cars` column, so a schema change to `cars`
is also a trigger change. v2.30.0 (#1155) added the verification columns
`owner_last_updated`, `vericode_sent_at` and `email_bounced` to both tables
and rebuilt all three triggers in the same migration; the column-by-column
reference and the trigger bodies live in
[DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md).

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

The `@disable_triggers` session variable suppresses the update trigger for bulk
maintenance that would otherwise flood the history. Use it deliberately and
sparingly.

`cars` is the only table with trigger-backed history. Changes to users and
profiles rely on discretionary `logger()` calls, which means they have no
database-level guarantee — see
[SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md#7-what-is-built-but-broken-or-incomplete).

## Changing the schema

All structural change goes through Phinx migrations, applied automatically on
deploy. Do not hand-edit the schema file, and do not use a FIX script for DDL.

See [Database Migrations and Deployment](Database-Migrations-and-Deployment) for
the workflow, and
[ADR-009](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-009-use-phinx-for-database-schema-migrations.md)
for why.

## Where to go next

| You need | Go to |
| --- | --- |
| Column types, keys, every field | [DATABASE.md][db] |
| How to write a migration | [Database Migrations and Deployment](Database-Migrations-and-Deployment) |
| The classes that read and write these tables | [CLASSES.md][classes] |
| Transfer workflow in detail | [Car Transfer System](Car-Transfer-System) |

[db]: https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md
[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — trimmed to the conceptual layer; column reference moved to DATABASE.md

**Previous**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) | **Home**: [Home](Home) | **Next**: [PHP Architecture and Class Design](PHP-Architecture-and-Class-Design)
