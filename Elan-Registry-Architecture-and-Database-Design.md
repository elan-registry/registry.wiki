# Elan Registry Architecture and Database Design

> **Last Updated**: 2026-09-22 | **Applies to**: v2.30.3+ | **UserSpice Version**: 6.x.x

The shape of the system in one page, and where to go for each part of it.

**What the registry does, and for whom** — capabilities by role, deliberate
omissions, known gaps — is in
**[SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)**.
This page covers how it is built.

## The stack

| Layer | Choice | Why |
| --- | --- | --- |
| Language | PHP 8.2+ | Shared hosting target; no build step for server code |
| Framework | UserSpice 6 | Auth, permissions, CSRF, admin panel out of the box — [ADR-001][adr1] |
| Database | MySQL 8.0+ | Schema changes via Phinx migrations — [ADR-009][adr9] |
| Frontend | Bootstrap 5.3.8, self-hosted | No CDN dependency in the CSP allowlist — [ADR-015][adr15] |
| Config | `.env` via `vlucas/phpdotenv` | Replaced an encrypted-env scheme — [ADR-014][adr14] |
| Edge | Cloudflare | Caching and CDN for US/EU/AU users |

Cloudflare **Rocket Loader and Email Obfuscation must stay disabled** — both
inject inline scripts that the CSP nonce policy rejects.

## The four layers

```text
app/        Application pages and API endpoints — project code
docs/       Public-facing guides, reference, car stories
users/      UserSpice core — never modify
usersc/     Project extensions and overrides — where your code goes
```

The `/users/` vs `/usersc/` split is the architectural decision everything else
rests on. UserSpice checks `usersc/` first for classes, templates, includes and
scripts, falling back to its own. That override layer is what makes framework
updates safe — and why modifying `/users/` breaks silently on the next one.

## Application structure

`app/` divides by audience, not by feature:

- **`app/owner/`** — everything a car owner or visitor sees: `cars/` (list,
  detail, edit, factory), `contact/`, `reports/`, `privacy.php`. Most of these
  are public; only `edit` and `contact` require a login.
- **`app/admin/`** — two separately-gated parents. `index.php` (admin **and**
  editor) carries car management, owner management, and account cleanup.
  `maintenance.php` (admin only) carries health, backups, and settings.
- **`app/api/`** — AJAX endpoints, organized by resource:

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

    style contact_fb fill:#e8f4f8
    style contact_owner fill:#e8f4f8
```

`app/api/admin/process-settings.php` and the admin Settings tab that called it
were deleted in #1067 — image/email/expiry config moved to checked-in PHP
constants (`usersc/includes/config.php`) and `.env`, closing a web-writable
path to reroute admin/feedback emails via a compromised admin session.

`shared/sitemap.php` is a documented exception to the `ApiResponse` convention:
XML output, no auth, no CSRF, no rate limit, because it must stay crawlable. More broadly (v2.30.1+, ADR-019), public read-only endpoints like `app/api/cars/list.php`, `factory-list.php`, `history.php`, and `app/api/shared/statistics.php` use rate limiting instead of CSRF tokens; sitemap.php remains the sole exception with neither.

`app/api/webhooks/` (v2.30.2) is a distinct pattern from everything else
under `app/api/`: it's the first endpoint authenticated by an external
service's own credential (a static bearer token in `Authorization`) rather
than a UserSpice session or CSRF token, because the caller — Brevo — has
neither. It stays out of `securePage()`/`$path` for the same reason
`app/api/cars/` and `app/api/shared/` do, but for the opposite direction:
those are unauthenticated by design for public callers; this one enforces
its own fail-closed auth instead of UserSpice's. See [External Integrations
and Infrastructure](External-Integrations-and-Infrastructure) for what it
does and [EMAIL_SYSTEM.md][email-system] for the auth contract.

## Security model

Defence in depth, with the page-level check first:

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

Three things about this model regularly surprise people:

- **`securePage()` is not "is this user logged in."** It resolves the path
  against UserSpice's `pages` table and applies whatever tier that row carries —
  which may be public. Public pages call it too.
- **`isRegistryAdmin()` means admin *or editor*** — it is `hasPerm([2, 3])`.
  Admin-only code uses UserSpice's `isAdmin()`, which matches level 2 alone.
- **A page is invisible until registered.** After adding one, run
  `21-Fix-Page-Permissions.php` on test, then production.

Beyond page access: CSRF tokens on every state-changing request, typed
exceptions carrying user-safe messages, `Input::raw()` for storage with escaping
at the render layer, and a strict CSP with nonces ([ADR-007][adr7]).

## Data model in one paragraph

`cars` is the core record, with owner fields deliberately denormalized onto it
for query performance ([ADR-002][adr2]) and kept in sync by triggers and an admin
re-sync tool. Ownership is a single column — `cars.user_id` — with no junction
table; the `car_user` table that once mirrored it was dropped in v2.26.2 after
the two drifted apart. Changes to `cars` are audited in `cars_hist` by database
trigger, not by application code.

**→ [Database Schema and Data Model](Database-Schema-and-Data-Model)** for the
diagrams and the patterns; **[DATABASE.md][db]** for columns.

## How code reaches the database

Project classes do not call `DB::getInstance()`. Since v2.29.1 they receive an
`ElanRegistry\DatabaseInterface` — required in the constructor for repositories
and services, optional and defaulting to the shared `dbi()` helper for domain
value objects like `Car` and `Owner`. `dbi()` returns a memoized `DbAdapter`
that wraps UserSpice's `\DB` as a 1:1 pass-through.

The point is testability: production behavior is unchanged, but a test can
inject a double that fails on demand, which is what allowed the mock database
in the unit bootstrap to be deleted. Because the adapter preserves `\DB`'s
semantics, `query()` still does not throw — callers must check `error()` rather
than reading an empty result as "no rows."

**→ [Customization and Integration Patterns](Customization-and-Integration-Patterns)**
for the constructor shapes; **[CLASSES.md][classes]** for per-class detail.

## Provisioning a database

A new environment is built from a vendored stock UserSpice 6.1.4 schema dump
plus the `AddElanregistryBaseline` migration, which reproduces the full
ElanRegistry-vs-stock diff, followed by Phinx seeds for reference data
(`car_models`, factory info) and base page permissions. The raw
`1-schema.sql` … `4-sample-data.sql` dumps this replaced were retired in
v2.29.1.

Long-lived environments (dev, test, prod) predate Phinx and already carry that
schema natively, so the baseline migration is stamped as applied rather than
run. Seeds are provisioning-only — the deploy hook runs `composer migrate`, not
`composer seed:run`.

**→ [Database Migrations and Deployment](Database-Migrations-and-Deployment)**
for the procedure.

## Where each part is documented

| Part | Page |
| --- | --- |
| Schema, relationships, audit triggers | [Database Schema and Data Model](Database-Schema-and-Data-Model) |
| Class organization and conventions | [PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) |
| Permissions and access control | [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control) |
| Images and file storage | [File Storage and Image Handling](File-Storage-and-Image-Handling) |
| Cloudflare, Brevo (incl. inbound webhooks & verification), cron transport, Maps, Turnstile | [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) |
| What users actually do | [Key User Flows](Key-User-Flows) |
| How a page boots | [Understanding the Page Framework](Understanding-the-Page-Framework) |
| Ownership transfer end to end | [Car Transfer System](Car-Transfer-System) |
| Why each decision was made | [Architecture Decision Records](Architecture-Decision-Records) |

Version history is not maintained here — `git log` and the
[GitHub releases](https://github.com/elan-registry/registry/releases) are
authoritative.

[adr1]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-001-userspice-authentication-framework.md
[adr2]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-002-denormalized-cars-table-cached-owner-data.md
[adr7]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-007-implement-content-security-policy-and-security-headers.md
[adr9]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-009-use-phinx-for-database-schema-migrations.md
[adr14]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-014-replace-secure-env-php-with-phpdotenv.md
[adr15]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-015-self-host-frontend-libraries.md
[db]: https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md
[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md
[email-system]: https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md

---

**Last Updated**: 2026-09-22
**Applies to Versions**: v2.30.3+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — version bumped for v2.30.3, no structural changes to this overview page (schema detail lives in Database-Schema-and-Data-Model.md)

**Previous**: [UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts) | **Home**: [Home](Home) | **Next**: [Database Schema and Data Model](Database-Schema-and-Data-Model)
