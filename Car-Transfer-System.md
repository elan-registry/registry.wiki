# Car Transfer System

> **Last Updated**: 2026-08-17 | **Applies to**: v2.29.0+ | **UserSpice Version**: 6.x.x

How a car record moves from one owner to another when a car changes hands.

## Overview

When someone buys an Elan that is already in the registry, they should not
create a second record for it — the car's history is the registry's value, and
duplicating it loses that. Instead they submit a **transfer request** against
the existing record, and a member of registry staff approves or denies it.

The workflow is designed to be:

- **Reviewed** — an administrator **or editor** decides every transfer. There
  is no path that moves a car automatically.
- **Auditable** — the request row records what was asked for, and an approved
  transfer writes a `cars_hist` entry with `operation = 'NEWOWNER'`.
- **Non-destructive** — the car keeps its identity and history across the
  change; only `cars.user_id` moves.

> **Who approves — a common misconception**
>
> The current owner does **not** approve transfers. They are notified by email
> when a request is filed against their car, but approval authority rests with
> staff.
>
> A peer-approval design — current owner approves directly, no staff review —
> was considered and **explicitly rejected** in
> [ADR-008](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-008-implement-self-service-car-ownership-transfer-workflow.md)
> as "Alternative D", because it removes admin oversight and assumes an email
> address that is often stale on decades-old records. The `security_token`
> column exists for that possible future design and is **currently unused** —
> see [Security](#security).

## The workflow

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as New owner
    participant API as transfer-request.php
    participant DB
    participant Mail as TransferEmailService
    actor Owner as Current owner
    actor Staff as Admin or editor

    Buyer->>API: Submits a car whose chassis already exists
    API->>DB: Look up cars by year + type + chassis
    API->>DB: INSERT car_transfer_requests (status = pending)
    API->>Mail: sendRequest() + sendAdminAlert()
    Mail-->>Owner: "Someone has requested your car"
    Mail-->>Staff: "New transfer request pending"
    Note over Owner: Notified only — no approve/deny link
    Staff->>DB: Approve (or deny) from the admin queue
    DB->>DB: status = completed, cars.user_id moves, cars_hist NEWOWNER
    Mail-->>Buyer: "Your request was approved / denied"
```

### 1. The request

**Entry point:** there is no "claim this car" button on the car detail page.
The request is triggered from the **Add Car** form — when a submitted chassis
matches an existing record, the submission becomes a transfer request instead
of a new car.

**Handler:** `app/api/cars/transfer-request.php`

Requirements, in the order the handler checks them:

1. `POST` with a valid CSRF token (`Token::check`)
2. The requester is logged in
3. The requester is under the `transfer_request` rate limit
4. Chassis, year, and model are present, and each field fits its column width
5. A car exists matching `year` + `type` + `chassis`
6. The requester does not already own it (`You already own this car`)
7. The requester has no active pending request for it — `hasPendingForCar()`,
   which excludes expired rows

On success the handler inserts a row with `status = 'pending'`, a 30-day
`expires_at`, and a **flat snapshot** of what was submitted (see
[Data model](#data-model)), then sends two emails.

### 2. Notification

`TransferEmailService::sendRequest()` notifies the current owner, and
`sendAdminAlert()` notifies staff. Both return `bool` and catch their own
exceptions — **an email failure does not roll back the request**. The failure
is written to the log with `LOG_CATEGORY_EMAIL_ERROR`, and the request stays
pending and visible in the admin queue.

The owner's email is a courtesy notification. It contains no approve or deny
link, because the owner has no approval authority.

### 3. Review

Requests appear in the admin queue on the **Car Management** tab
(`app/admin/includes/tab-car_mgmt.php`), populated by
`getPendingWithCarAndUsers()` — which returns only requests that are still
`pending` **and** not past `expires_at`.

**Approve** — `app/admin/includes/process-transfer-approve.php`:

```php
requireAdminAjax('transfer approval');   // line 28
```

`requireAdminAjax()` calls `isRegistryAdmin()`, which is `hasPerm([2, 3])` —
so **administrators and editors both qualify**. The same call also enforces
CSRF and rate limiting.

The approval itself is transactional, and ordered to be safe when two admins
act at once:

```php
$db->beginTransaction();

// 1. Claim the request atomically. updateStatus() returns false if no row
//    matched — i.e. another admin already processed it (TOCTOU gate).
if (!$repo->updateStatus($transferId, TransferStatus::Completed, $note)) {
    throw new CarTransferException(/* ... */ 'This request was already processed by another admin.');
}

// 2. Move ownership. Car::transfer() writes cars_hist with operation NEWOWNER.
$car->transfer($transfer->requested_by_user_id, $reason, 'NEWOWNER', $adminId);

$db->commit();
```

Claiming the row **before** moving the car is deliberate: if a second admin is
mid-approval, their `updateStatus()` matches nothing, returns `false`, and they
see "already processed" rather than causing a double transfer.

**Deny** — `app/admin/includes/process-transfer-deny.php` uses the same guard
and the same TOCTOU gate, but only writes `status = 'denied'`. Nothing about
the car changes.

### 4. Outcome

After the transaction commits, `sendResponse()` tells the requester the result.
Like the request emails this is best-effort — a mail failure is logged, and the
transfer has already happened.

## Data model

Table: `car_transfer_requests`. The columns most often referenced:

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | INT UNSIGNED | Request identifier |
| `existing_car_id` | INT UNSIGNED | The car being requested (FK to `cars.id`) |
| `requested_by_user_id` | INT UNSIGNED | Who asked (FK to `users.id`) |
| `status` | ENUM | `pending`, `approved`, `denied`, `completed`, `expired` |
| `request_date` | TIMESTAMP | Set on insert |
| `expires_at` | TIMESTAMP | `request_date + 30 days` |
| `security_token` | VARCHAR(64) | Written, never read — see [Security](#security) |
| `admin_notes` | TEXT | Who acted, and why |
| `completed_date` | TIMESTAMP | Stamped when the status becomes terminal |
| `denial_reason` | TEXT | Optional context on denial |
| `submitted_*` | various | Flat snapshot of the submission |

**The snapshot is flat columns, not JSON.** `submitted_chassis`,
`submitted_year`, `submitted_model`, `submitted_series`, `submitted_variant`,
`submitted_type`, `submitted_color`, `submitted_engine`, `submitted_comments`,
plus the requester's contact details at the time of the request
(`submitted_email`, `submitted_fname`, `submitted_lname`, `submitted_city`,
`submitted_state`, `submitted_country`). Preserving these means a later dispute
can be settled against what was actually claimed, even if the requester's
profile has changed since.

## Status values

The `status` enum defines five values. Production writes three:

| Status | Written by | Terminal |
| --- | --- | --- |
| `pending` | `transfer-request.php`, on insert | No |
| `completed` | `process-transfer-approve.php` | Yes |
| `denied` | `process-transfer-deny.php` | Yes |
| `expired` | `usersc/scripts/after_user_deletion.php`, via raw SQL | Yes |
| `approved` | **nothing** | No |

**`approved` is never written.** A request goes straight from `pending` to
`completed`. The enum case exists so that any historical row carrying the value
can be read back without a `ValueError` — do not write new code that sets it.

**`expired` is only written by account deletion.** When a user is deleted, the
post-deletion hook expires the non-terminal requests they initiated so no
orphaned rows remain. There is **no scheduled job** that expires requests when
`expires_at` passes — expiry is enforced at query time instead.

```mermaid
stateDiagram-v2
    [*] --> pending : request submitted
    pending --> completed : admin/editor approves
    pending --> denied : admin/editor denies
    pending --> expired : requester's account deleted
    completed --> [*]
    denied --> [*]
    expired --> [*]
```

### How expiry actually works

A row past its `expires_at` still has `status = 'pending'` in the database.
Nothing sweeps it. Expiry is applied by the queries that need it:

- **Applies `expires_at > NOW()`** — `hasPendingForCar()`,
  `getPendingWithCarAndUsers()`, `countPending()`. An expired request therefore
  stops blocking a resubmission and drops out of the admin queue.
- **Does not apply it** — `findPendingById()`, `findPendingWithCarById()`,
  which filter on `status = 'pending'` only.

Because the approve and deny handlers use `findPendingWithCarById()`, **an
admin holding a direct request ID can still act on an expired request.** In
practice the ID comes from the queue, which already filters — but it is a real
gap worth knowing when writing new callers.

## Security

**Authorization is the whole control.** Both handlers open with
`requireAdminAjax()`, which enforces admin-or-editor permission, a valid CSRF
token, and the rate limit in a single call. There is no ownership check on
approval, because the current owner is not a party to the decision.

```php
// ✅ How approval is actually gated
requireAdminAjax('transfer approval');

// ❌ Do NOT gate on current ownership — the owner does not approve transfers
// if ((int)$car->data()->user_id !== (int)$user->data()->id) { die(); }
```

**`security_token` is not a security control today.** Each request generates
`bin2hex(random_bytes(32))` and stores it, but **no production code reads or
compares it**. Approval identifies a request by its integer `id`. The column is
reserved for a possible future owner-facing approve/deny link. Treat it as
inert: do not describe it as protecting anything, and do not build a flow that
assumes it is validated.

**Atomicity.** Ownership changes inside a transaction, with the status claim
first, so concurrent approvals cannot both succeed.

**Audit.** A completed transfer writes a `cars_hist` row with
`operation = 'NEWOWNER'` via a database trigger — that record is not
discretionary. Application events additionally go through `logger()` with
`LogCategories::LOG_CATEGORY_CAR_TRANSFER` (and `..._CAR_TRANSFER_ERROR` on
failure).

**Account deletion.** Deleting a user expires the transfer requests they
initiated, and reassigns cars they owned to the `noowner` system account rather
than deleting the records. See
[ADR-010](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-010-use-noowner-system-account-for-gdpr-compliant-user-deletion.md).

## Common situations

**The current owner never responds.** Nothing stalls — their response was never
required. Staff review the request on its merits and decide.

**Two people request the same car.** Each gets a row; `hasPendingForCar()` only
blocks the *same* requester filing twice. Whichever request staff approve first
claims the car; approving the second then fails its TOCTOU gate with "already
processed".

**A request passes 30 days.** It stays `pending` in the table but drops out of
the admin queue and stops blocking a fresh request from the same person. No
notification is sent.

**The wrong car was transferred.** There is no undo. Correct it with a direct
reassignment from the Car Management tab, which writes its own history entry.

## Data access — CarTransferRepository

All SQL for `car_transfer_requests` is consolidated in
`ElanRegistry\Transfer\CarTransferRepository` (v2.25.6, issue #1062). Callers do
not write raw `$db->query()` against this table.

**Location:** `usersc/classes/Transfer/CarTransferRepository.php`

**Read methods:**

| Method | Returns | When to use |
| --- | --- | --- |
| `findById(int $id)` | `?object` | Load any request by ID (admin detail view) |
| `findPendingById(int $id)` | `?object` | Fast check before approve/deny: returns `id` + `requested_by_user_id` only |
| `findPendingWithCarById(int $id)` | `?object` | Full row + car join, used by the approve/deny handlers |
| `hasPendingForCar(int $carId, int $userId)` | `bool` | Prevent duplicate submission — active pending only (`expires_at > NOW()`) |
| `getPendingWithCarAndUsers()` | `array` | Admin queue: active pending requests joined to car + owner + requester |
| `getTodayStatusCounts()` | `array` | Admin dashboard: today's completed/denied counts |
| `countPending()` | `int` | Admin header badge |

**Write methods:**

| Method | Returns | Notes |
| --- | --- | --- |
| `create(array $fields)` | `int` (new ID > 0) | Throws if the insert fails or returns no ID |
| `updateStatus(int $id, TransferStatus $status, string $adminNotes)` | `bool` | Takes the `TransferStatus` enum (v2.26.2+), not a string. `true` = row updated; `false` = no row matched, meaning another admin acted first. Terminal statuses also stamp `completed_date = NOW()`. |

**Error contract:** every method throws on a DB error — fail-closed, so a caller
cannot silently proceed when the database is unavailable. `updateStatus()`
deliberately distinguishes TOCTOU (`false`) from infrastructure failure
(throws), so callers can show "already processed" without catching a generic
exception.

**Tests:** `tests/unit/transfer/CarTransferRepositoryTest.php` (mocked) and
`tests/integration/transfer/CarTransferRepositoryIntegrationTest.php` (real DB).
The workflow end to end is covered by
`tests/integration/transfer/CarTransferWorkflowTest.php`.

## Email notifications — TransferEmailService

**Location:** `usersc/classes/Transfer/TransferEmailService.php` (v2.25.3+)

**Dependencies (injectable):** a `DB` instance, and a mailer callable —
production wires this to Brevo; tests substitute a spy.

**Methods:**

| Method | Sends to | When |
| --- | --- | --- |
| `sendRequest(int $id)` | Current owner | A request is filed against their car |
| `sendAdminAlert(int $id)` | Registry admins | A request needs review |
| `sendResponse(int $id, bool $approved, string $notes, ?int $previousOwnerId)` | Requester, and the previous owner | Staff approved or denied |

All three return `bool` and catch their own exceptions, so a mail outage never
rolls back a transfer. Templates live in `app/views/email/`.

The service exists because the previous procedural include did DB and mail work
at file scope, which made the flows untestable (issue #1030). Every path is now
exercised in `tests/unit/transfer/TransferEmailServiceTest.php` with a DB spy
and a null mailer.

## Related pages

- [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control) — the permission levels behind `hasPerm([2, 3])`
- [Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept) — owner vs. user data
- [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) — database structure
- [ADR-008](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-008-implement-self-service-car-ownership-transfer-workflow.md) — why this workflow, and which alternatives were rejected
- [SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md) — how transfers fit the rest of the registry

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — rewritten against shipped code and ADR-008

**Previous**: [Page Manager](Page-Manager) | **Home**: [Home](Home) | **Next**: [Database Migrations and Deployment](Database-Migrations-and-Deployment)
