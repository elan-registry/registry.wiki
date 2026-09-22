# Key User Flows

> **Last Updated**: 2026-09-22 | **Applies to**: v2.30.3+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.
>
> Diagrams added: Registry Search Flow, Contact Owner Flow, Verification Flow

## Registering a Vehicle

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant E as Add/Edit Car form
    participant V as Chassis validation endpoint
    participant C as Chassis availability endpoint
    participant A as Save endpoint
    participant Car as Car Class
    participant DB as MySQL

    U->>E: Navigate to Add Car
    E->>U: Display form (Details, Comments, Photos)
    U->>V: Enter chassis number (AJAX)
    V->>U: Validate format
    U->>C: Check uniqueness (AJAX)
    C->>DB: SELECT WHERE chassis = ?
    C->>U: Available / Taken (triggers transfer flow if taken)
    U->>A: Submit form (POST + CSRF + images via FilePond)
    A->>A: CSRF check + input validation
    A->>Car: Car::create($fields)
    Car->>DB: INSERT INTO cars
    DB-->>DB: cars_insert trigger → cars_hist
    Car->>Car: Process & store images
    A->>U: ApiResponse::success() with car_id
```

Exact endpoint filenames live under `app/api/cars/` and change more often
than this diagram should — see
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) and
[CLASSES.md](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
for the current names.

## Searching the Registry

```mermaid
sequenceDiagram
    participant U as User
    participant P as Registry listing page
    participant DT as DataTables JS
    participant G as List endpoint
    participant S as CarDataTablesService
    participant DB as MySQL

    U->>P: Visit registry page
    P->>U: Render page with DataTables init
    DT->>G: AJAX POST with CSRF + search + sort + pagination
    G->>G: CSRF check + validate params
    G->>S: CarDataTablesService::getDataTablesData()
    S->>DB: Prepared statement search
    DB-->>S: Result rows
    S-->>G: Formatted row data
    G-->>DT: JSON response
    DT->>U: Render rows with CarView image carousels
```

The listing page lives under `app/owner/cars/`, and the AJAX endpoint under
`app/api/cars/` — see
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) for
current filenames. `CarDataTablesService`
(`usersc/classes/Car/CarDataTablesService.php`) executes the prepared-statement
search and returns paginated results in the standard `ApiResponse` shape.

## Ownership Transfer

See [Car Transfer System](Car-Transfer-System) for the full flow, validation
rules, status model, and edge cases — that page is verified against current
code and this page would only duplicate it (with a real risk of going stale
independently, which is what happened previously: an earlier version of this
section implied `status` moves through an `approved` state before
`completed`, which [Car Transfer System](Car-Transfer-System) documents as
never actually written).

## Contacting a Car Owner

1. User views car details, clicks "Contact Owner"
2. Taken to the contact form under `app/owner/contact/`, with the car
   pre-selected
3. Sender and recipient info pre-filled from database
4. User writes message (max 2000 chars), submits with CSRF token
5. The endpoint under `app/api/contact/` validates and sends email to the
   car owner with the sender's contact info; inline success/error feedback
   via `ElanRegistryAPI`, no full page reload
6. Logged to audit trail

```mermaid
sequenceDiagram
    participant U as User
    participant D as Car details page
    participant O as Contact owner form
    participant S as Send-email endpoint
    participant DB as MySQL
    participant E as email function

    U->>D: View car details
    U->>O: Click Contact Owner
    O->>DB: Load sender and recipient from users table
    O->>U: Display form with pre-filled names
    U->>S: POST message + CSRF token
    S->>S: CSRF check + validate message
    S->>DB: Verify from_user_id and to_user_id
    S->>E: email to car owner
    S->>S: logger audit trail
    S->>U: Inline success/error response
```

## Managing Owner Profile

Owners manage their profile via the UserSpice account page. Location data is
captured using a `LocationPicker` frontend component that calls
`LocationService` for autocomplete. Because the owner's location is
denormalized onto every one of their cars (see
[Database Schema and Data Model](Database-Schema-and-Data-Model#2-owner-data-is-deliberately-duplicated-onto-cars)),
a profile location change has to propagate to those cached columns — the
exact mechanism (which class, which method) is implementation detail that
belongs with that page, not restated here.

## Verifying or Reporting a Car Sold

Owners receive periodic verification emails linking to an unauthenticated
landing page where they can confirm a car's current information, mark it as
sold, or report an issue — no login required. This flow allows owners to keep
their registry records current without needing admin intervention.

```mermaid
sequenceDiagram
    participant Owner as Car Owner
    participant Email as Email client
    participant Link as Verification link
    participant Page as Verification page
    participant Handler as Verification endpoint
    participant DB as MySQL

    Owner->>Email: Receive verification email
    Email->>Owner: Render email with car info & one-click link
    Owner->>Link: Click verification link
    Link->>Page: Load public verification page
    Page->>Owner: Display car info form (read-only)
    Owner->>Owner: Review info, choose action
    Owner->>Handler: Submit (confirm current, mark sold, report issue, or opt-out)
    Handler->>DB: Update cars.last_verified + email_suppressed or email_bounced
    Handler->>Owner: Success confirmation
```

The verification landing page lives at `app/verify/verify_car.php`. The page
composition uses view partials under `app/views/cars/_verify_*.php`. The
send pipeline is orchestrated by classes in `usersc/classes/Car/` —
`CarVerificationManager`, `CarVerificationSendService`, `CarVerificationEmailComposer` —
and scheduled via a guarded cron job (`users/cron/send_verification_batch.php`,
`usersc/classes/Cron/SendVerificationBatchJob.php`). Exact filenames and method
signatures change more often than this diagram should — see
[CLASSES.md](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
for current names.

## Marking a Car as Sold

Marking a car as sold is **admin-only**, via the admin dashboard's Manage
Cars tab. Owners cannot mark their own cars as sold through the UI directly
— they may do so via the verification email (see "Verifying or Reporting a
Car Sold" above), or they must contact an administrator. See
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) for
the `Car` class method that implements it.

## Admin Workflow Overview

Admin functionality is split across two separately-gated parents (see
[Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design#application-structure)):
a tabbed dashboard open to admins and editors, and a single maintenance page
open to admins only.

```mermaid
flowchart TD
    Admin["Admin Dashboard<br>(admin + editor)"] --> T1["Car/Owner Relationships"]
    Admin --> T2["Manage Cars"]
    Admin --> T3["Manage Owners"]
    Admin --> T4["Account Cleanup"]

    Maint["Maintenance page<br>(admin only, no tabs)"] --> M1["Backups"]
    Maint --> M2["One-time / repeatable FIX scripts"]
    Maint --> M3["Registry settings"]

    T1 --> T1A["Pending transfer queue"]
    T1 --> T1B["Approve / Deny transfers"]
    T1 --> T1C["Car reassignment & merging"]

    T2 --> T2A["Search/edit individual cars"]
    T2 --> T2B["Bulk operations"]
    T2 --> T2C["Mark as sold/verified"]

    T3 --> T3A["Search/edit owner profiles"]
    T3 --> T3B["Location sync via LocationService"]
    T3 --> T3C["Merge duplicate accounts"]

    T4 --> T4A["Incomplete profiles"]
    T4 --> T4B["Spam/inactive detection"]
```

The dashboard's tab set and the maintenance page's single-page-no-tabs
design (#1225) are both implementation facts that will change with the
code — verify against `app/admin/index.php` and `app/admin/maintenance.php`
rather than assuming this diagram stays current indefinitely.

---

**See also**:
[Database Schema and Data Model](Database-Schema-and-Data-Model) for transfer table structure |
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) for Car class

---

**Elan Registry UserSpice Integration Wiki**
[Home](Home) |
[Services](UserSpice-Services-and-Core-Concepts) |
[Architecture](Elan-Registry-Architecture-and-Database-Design) |
[Registry Installation](Registry-Installation) |
[Framework](Understanding-the-Page-Framework) |
[Security](UserSpice-Integration-and-Access-Control) |
[Patterns](Customization-and-Integration-Patterns) |
[Development](Development-Patterns) |
[Tools](Developer-Tools) |
[Quick Ref](Quick-Reference) |
[Help](Troubleshooting-Guide)

**Repository**: [Elan Registry on GitHub](https://github.com/elan-registry/registry)
**Issue**: [#566 - UserSpice Framework Documentation](https://github.com/elan-registry/registry/issues/566)

---

**Last Updated**: 2026-09-22
**Applies to Versions**: v2.30.3+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — corrected pre-reorg paths throughout (`app/cars/` → `app/owner/cars/`, `app/contact/` → `app/owner/contact/`), removed a nonexistent `chassis-lookup.php` reference, rewrote the Admin Workflow diagram against the current 4-tab dashboard + single-page maintenance split (#1225), and dropped the duplicate Ownership Transfer diagram in favor of Car Transfer System, which documents the status model correctly
