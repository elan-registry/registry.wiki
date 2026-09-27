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
        datetime ctime
        datetime mtime
        varchar vericode
        datetime last_verified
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
        datetime timestamp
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

> **Note:** The application does not read `elan_image_max`, `elan_admin_emails`,
> or these related columns: `elan_image_dir`, `elan_image_upload_max_size`,
> `elan_image_display_max_size`, `elan_image_thumbnail_sizes`, and
> `elan_feedback_email`. These columns remain in `settings`. Image and email
> configuration uses PHP constants and `.env` values. See
> [File Storage and Image Handling](File-Storage-and-Image-Handling) for image
> settings.

## Two patterns explain most of the schema

### 1. Ownership is one column

`cars.user_id` is the single authoritative statement of who owns a car. There
is no junction table and no many-to-many sharing.

No junction table stores car ownership. Use `cars.user_id` as the authoritative
owner ID. Do not write queries that join through `car_user` or `car_user_hist`.

### 2. Owner data is deliberately duplicated onto `cars`

Ten columns on `cars` — `fname`, `lname`, `email`, `city`, `state`, `country`,
`lat`, `lon`, `website`, `join_date` — are copies of the owner's profile.

This is intentional. The car list and map render thousands of rows with owner
name and location. The duplicated fields avoid a join to `users` and `profiles`
for every row. See
[ADR-002](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-002-denormalized-cars-table-cached-owner-data.md).

The cost is that two places hold the same fact, so they can diverge. Three
mechanisms keep them together:

- Profile edits propagate through `Owner::syncLocationToCars()`
- Ownership transfers rewrite the cached fields as part of the transfer
- An admin re-sync tool repairs drift

**Never write the cached columns directly.** Update the profile and let the sync
run. A direct write is overwritten by the next sync.

## Audit trail

Database triggers record changes to `cars` in `cars_hist`. The triggers also
record writes that bypass the normal application path.

The trigger bodies mirror every `cars` column. Update the triggers when you
change the `cars` schema. The column reference and trigger bodies are in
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
**Content-Review-Status**: Reviewed — covers schema concepts. See DATABASE.md for the column reference.

**Previous**: [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) | **Home**: [Home](Home) | **Next**: [PHP Architecture and Class Design](PHP-Architecture-and-Class-Design)
