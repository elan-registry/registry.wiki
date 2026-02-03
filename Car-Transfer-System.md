# Car Transfer System

This page explains the car ownership transfer workflow in Elan Registry—how vehicles are transferred from one owner to another with built-in approval and audit mechanisms.

## Overview

The car transfer system is a multi-step workflow designed to ensure that ownership transfers are:
- **Consensual**: Current owner must approve the transfer
- **Auditable**: All steps are logged for compliance
- **Secure**: Unique tokens protect against unauthorized changes
- **Flexible**: Admins can override or complete transfers manually

The transfer process involves four key steps, with status tracking and notifications at each stage.

## Transfer Request Data Structure

All transfer information is stored in the `car_transfer_requests` table:

| Field | Type | Purpose |
|-------|------|---------|
| `id` | INT | Request unique identifier |
| `status` | VARCHAR | Current state (pending, completed, denied) |
| `requesting_user_id` | INT | FK to users.id (who requested the transfer) |
| `car_id` | INT | FK to cars.id (which car is being transferred) |
| `security_token` | VARCHAR | Unique validation token for current owner |
| `token_expires_at` | DATETIME | When token expires (security window) |
| `submitted_data` | JSON | Snapshot of car data submitted with request |
| `admin_notes` | TEXT | Optional administrator comments |
| `denial_reason` | TEXT | Why transfer was denied (if denied) |
| `created_at` | DATETIME | When request was submitted |
| `updated_at` | DATETIME | Last modification time |
| `approved_at` | DATETIME | When approved (null if pending/denied) |
| `denied_at` | DATETIME | When denied (null if pending/completed) |

### Submitted Data JSON Structure

The `submitted_data` field stores the car information provided during transfer request:

```json
{
  "chassis": "SBF2H25K5EC012345",
  "body_color": "Red",
  "interior_color": "Black",
  "engine_number": "2B000L",
  "model_code": "14K",
  "production_date": "1967-03-15",
  "mileage": 45000,
  "condition_notes": "Excellent original condition"
}
```

This snapshot is preserved for audit purposes and prevents silent data changes during transfers.

## Transfer Status Values and State Machine

The `status` field tracks transfer progression through three states:

| Status | Initial? | Final? | Meaning | Valid Transitions |
|--------|----------|--------|---------|-------------------|
| `pending` | Yes | No | Awaiting current owner approval | → completed, → denied |
| `completed` | No | Yes | Transfer approved and executed | (none—terminal state) |
| `denied` | No | Yes | Transfer rejected by owner or admin | (none—terminal state) |

### State Machine Rules

- **All transfers start as `pending`** when the requesting user submits the form
- **Only one transition per request**: Once a request reaches `completed` or `denied`, it cannot change
- **Terminal states are immutable**: Historical records must never be modified for audit compliance
- **No backward transitions**: A completed transfer cannot be returned to pending

### Database Constraint

```sql
-- Enforce state machine rules
CONSTRAINT check_transfer_status_valid
CHECK (status IN ('pending', 'completed', 'denied'))
```

## Transfer Workflow: Four Steps

### Step 1: Request Initiation

**When**: New owner submits transfer request form

**What Happens**:
1. Form submission with car details and new owner info
2. Validation of all required fields
3. Security token generated (random, unique)
4. Request stored in `car_transfer_requests` with status `pending`
5. Timestamp recorded in `created_at`
6. Current owner notified with approval link containing token

**Database Transaction**:
```sql
INSERT INTO car_transfer_requests
(requesting_user_id, car_id, status, security_token,
 token_expires_at, submitted_data, created_at)
VALUES (?, ?, 'pending', ?, DATE_ADD(NOW(), INTERVAL 7 DAY), ?, NOW());
```

**Visual Flow**:
```
New Owner Submits Request
    ↓
System Validates Form
    ↓
Generate Security Token
    ↓
Create car_transfer_requests Record
    ↓
Send Notification to Current Owner
    ↓
[PENDING STATE - Awaiting Approval]
```

**Developer Context**:

In your transfer request handler, ensure you:
- Validate all submitted car data
- Generate a cryptographically secure token
- Set token expiration window (recommend 7 days)
- Store a JSON snapshot of submitted data
- Queue notification to current owner

```php
// Example token generation (use in your code)
$token = bin2hex(random_bytes(32));  // 64-character hex string
$expiresAt = date('Y-m-d H:i:s', strtotime('+7 days'));

$db->insert('car_transfer_requests', [
    'requesting_user_id' => $requestingUserId,
    'car_id' => $carId,
    'status' => 'pending',
    'security_token' => $token,
    'token_expires_at' => $expiresAt,
    'submitted_data' => json_encode($submittedData),
    'created_at' => date('Y-m-d H:i:s')
]);
```

### Step 2: Current Owner Review

**When**: Current owner receives notification and reviews request

**What Happens**:
1. Current owner clicks approval link (contains token)
2. System verifies token matches request and is not expired
3. Current owner sees request summary:
   - New owner details
   - Car being transferred
   - Submitted data
   - Transfer history (if any)
4. Current owner chooses: APPROVE or DENY
5. If denied, optional reason text recorded
6. Response recorded with timestamp

**Validation Checks**:
- Token exists and matches request
- Token has not expired
- Current owner is authenticated
- Car still exists and owner hasn't changed

**Database Updates**:

If **APPROVED**:
```sql
UPDATE car_transfer_requests
SET status = 'completed',
    approved_at = NOW(),
    updated_at = NOW()
WHERE id = ? AND security_token = ?;
```

If **DENIED**:
```sql
UPDATE car_transfer_requests
SET status = 'denied',
    denial_reason = ?,
    denied_at = NOW(),
    updated_at = NOW()
WHERE id = ? AND security_token = ?;
```

**Visual Flow**:
```
Current Owner Receives Notification
    ↓
Clicks Approval Link (token validated)
    ↓
Reviews Request Details
    ↓
    ├→ [Chooses APPROVE] → Status: completed
    │
    └→ [Chooses DENY] → Status: denied
         (with optional reason)
```

**Developer Context**:

Implement robust token validation:

```php
// Validate approval request
$request = $db->query(
    "SELECT * FROM car_transfer_requests
     WHERE id = ? AND security_token = ? AND status = 'pending'",
    [$requestId, $token]
)->first();

if (!$request) {
    ApiResponse::notFound('Request not found or expired')->send();
}

if (strtotime($request->token_expires_at) < time()) {
    ApiResponse::error('Token has expired')->send();
}

// Verify current owner
$car = new Car($request->car_id);
if ($car->data()->owner_id !== (int)$user->data()->id) {
    ApiResponse::forbidden('You are not the current owner')->send();
}

// Process approval/denial
if (Input::get('action') === 'approve') {
    // Step 3 will complete the transfer
} else if (Input::get('action') === 'deny') {
    $denyReason = Input::sanitize('reason');
    // Update status to denied
}
```

### Step 3: Admin Overview (Optional)

**When**: Administrators review pending transfers in Page Manager

**Purpose**:
- Bulk visibility into pending transfers
- Ability to manually approve/deny
- Power to add administrative notes
- Rare case handling (owner email wrong, lost contact, etc.)

**Admin Actions**:
- View all pending transfers with filtering
- Review submitted car data
- Add administrative notes
- Manually approve or deny transfer
- Search by car, owner, or date

**Not Required For**: Normal transfer flow (admin is optional, only for edge cases)

**Visual Flow**:
```
[Transfer in PENDING state]
    ↓
Admin Reviews in Page Manager
    ↓
    ├→ [Manual Approval] → Status: completed
    │   (e.g., if owner lost contact)
    │
    ├→ [Manual Denial] → Status: denied
    │   (e.g., due to policy violation)
    │
    └→ [Add Notes & Wait] → Status: still pending
        (for follow-up handling)
```

**Database Update**:
```sql
UPDATE car_transfer_requests
SET admin_notes = ?,
    updated_at = NOW()
WHERE id = ?;
```

### Step 4: Completion

**When**: Transfer is approved (either by owner or admin)

**What Happens**:
1. Car ownership transferred to requesting user
2. Car data updated with submitted information
3. `car_transfer_requests` status changed to `completed`
4. All changes logged to audit trail
5. Historical records created in `cars_hist` and `car_user_hist`
6. Requesting user and current owner both notified

**Database Transactions**:

```sql
-- 1. Update car ownership
UPDATE cars
SET owner_id = ?,
    owner_name = ?,
    owner_location = ?,
    updated_at = NOW()
WHERE id = ?;

-- 2. Update car_user relationship
UPDATE car_user
SET user_id = ?,
    updated_at = NOW()
WHERE car_id = ?;

-- 3. Update car details from submitted data
UPDATE cars
SET body_color = ?,
    interior_color = ?,
    engine_number = ?,
    -- ... other submitted fields
    updated_at = NOW()
WHERE id = ?;

-- 4. Create historical record
INSERT INTO cars_hist
(car_id, action, data, user_id, created_at)
VALUES (?, 'TRANSFER', ?, ?, NOW());

-- 5. Update transfer request status
UPDATE car_transfer_requests
SET status = 'completed',
    approved_at = NOW(),
    updated_at = NOW()
WHERE id = ?;

-- 6. Log to audit trail
INSERT INTO audit
(user_id, action, page, created_at)
VALUES (?, 'CAR_TRANSFER_COMPLETED', '/app/cars/transfer', NOW());
```

**Visual Flow**:
```
Approval Received
    ↓
Transfer Car Ownership
    ↓
Update Car Data
    ↓
Create Historical Records
    ↓
Update Request Status to 'completed'
    ↓
Log to Audit Trail
    ↓
Notify Both Users
    ↓
[COMPLETED STATE - Transfer Finished]
```

**Developer Context**:

Wrap completion in a transaction to ensure atomicity:

```php
try {
    $db->beginTransaction();

    // Get submitted data
    $submitted = json_decode($request->submitted_data, true);

    // Get new owner info
    $newOwner = getUserWithProfile($request->requesting_user_id);

    // Update car ownership
    $db->query(
        "UPDATE cars SET owner_id = ?, owner_name = ?,
         owner_location = ?, updated_at = NOW() WHERE id = ?",
        [$newOwner->id, $newOwner->fname, $newOwner->city, $carId]
    );

    // Update submitted car data
    $db->query(
        "UPDATE cars SET body_color = ?, interior_color = ?,
         engine_number = ? WHERE id = ?",
        [$submitted['body_color'], $submitted['interior_color'],
         $submitted['engine_number'], $carId]
    );

    // Create historical record
    $db->insert('cars_hist', [
        'car_id' => $carId,
        'action' => 'TRANSFER',
        'data' => json_encode($submitted),
        'user_id' => (int)$user->data()->id,
        'created_at' => date('Y-m-d H:i:s')
    ]);

    // Mark request as completed
    $db->query(
        "UPDATE car_transfer_requests SET status = 'completed',
         approved_at = NOW() WHERE id = ?",
        [$requestId]
    );

    // Log action
    logger((int)$user->data()->id,
           LogCategories::LOG_CATEGORY_TRANSFER_COMPLETE,
           "Transferred car {$carId} to {$newOwner->fname}");

    $db->commit();

} catch (Exception $e) {
    $db->rollBack();
    throw $e;
}
```

## Common Workflows and Examples

### Scenario 1: Standard Approval Flow

**Actor**: Current owner, approving a legitimate transfer request

```
Day 1, 10:00 AM
├─ New owner submits transfer request
├─ Request ID 42 created (status: pending)
├─ Current owner receives email

Day 1, 2:00 PM
├─ Current owner clicks email link
├─ Reviews request (new owner: John Doe)
├─ Clicks "Approve"
└─ Transfer completed automatically
   ├─ Car ownership transferred
   ├─ Request status: completed
   └─ Both users notified
```

### Scenario 2: Denial With Reason

**Actor**: Current owner, denying transfer due to concerns

```
Day 1, 10:00 AM
├─ New owner submits transfer request
├─ Request ID 43 created (status: pending)
├─ Current owner receives email

Day 2, 9:00 AM
├─ Current owner reviews request
├─ Clicks "Deny"
├─ Enters reason: "Not ready to sell yet, reconsidering"
└─ Request status: denied
   ├─ New owner notified
   └─ Car still owned by original owner
```

### Scenario 3: Expired Token

**Actor**: Current owner, delayed response beyond 7 days

```
Day 1, 10:00 AM
├─ Request created
├─ Token valid until: Day 8, 10:00 AM
├─ Current owner receives email

Day 10, 2:00 PM
├─ Current owner tries to click link
├─ Token validation fails
└─ System message: "This approval link has expired"
   ├─ Request still pending
   ├─ New owner can submit new request
   └─ A new token will be generated
```

### Scenario 4: Admin Override

**Actor**: Admin, manually approving due to owner unresponsive

```
Day 1-7: Normal flow (pending, owner no response)

Day 8
├─ Admin checks Page Manager
├─ Sees pending transfer for 7 days
├─ Adds note: "Owner unresponsive, approved per policy"
├─ Clicks "Approve"
└─ Transfer completed
   ├─ Car transferred immediately
   ├─ Request status: completed
   └─ Audit shows admin approval
```

### Scenario 5: Token Expiration and New Request

**Actor**: New owner, resubmitting after token expired

```
First Attempt (Day 1)
├─ Request ID 44 created
├─ Token valid 7 days
└─ Current owner doesn't respond

Day 10 (Current owner still unresponsive)
├─ New owner resubmits transfer request
├─ Request ID 45 created
├─ NEW token generated
├─ Request ID 44 remains pending (not deleted)
└─ Current owner gets new notification
```

## Validation Patterns

### Required Field Validation

All car transfer requests must include:

```php
$required = [
    'chassis' => 'Vehicle chassis number',
    'model_name' => 'Model name',
    'body_color' => 'Body color',
    'interior_color' => 'Interior color',
    'engine_number' => 'Engine number',
    'model_code' => 'Model code',
];

foreach ($required as $field => $label) {
    if (empty(Input::get($field))) {
        ApiResponse::error("Missing required field: {$label}")->send();
    }
}
```

### Token Security Validation

```php
// ✅ CORRECT: Validate token security
$request = $db->query(
    "SELECT * FROM car_transfer_requests
     WHERE id = ? AND security_token = ?
     AND status = 'pending'",
    [$requestId, $submittedToken]
)->first();

if (!$request) {
    ApiResponse::unauthorized('Invalid approval token')->send();
}

if (strtotime($request->token_expires_at) < time()) {
    ApiResponse::error('Approval link has expired')->send();
}

// ✅ CORRECT: Verify ownership before approval
$car = new Car($request->car_id);
if ((int)$car->data()->owner_id !== (int)$user->data()->id) {
    ApiResponse::forbidden('You are not the current owner')->send();
}
```

### Anti-Patterns (DON'T DO THIS)

```php
// ❌ WRONG: No token validation
$request = $db->query(
    "SELECT * FROM car_transfer_requests WHERE id = ?",
    [$requestId]
)->first();
// Anyone could approve any transfer!

// ❌ WRONG: No expiration check
if ($request) {
    // Approve without checking token_expires_at
}

// ❌ WRONG: Approving without owner check
// Update car ownership without verifying current owner
$db->query("UPDATE cars SET owner_id = ? WHERE id = ?", ...);
```

## Database Indexes

Key indexes for transfer performance:

```sql
CREATE INDEX idx_car_transfer_requests_status
ON car_transfer_requests(status);

CREATE INDEX idx_car_transfer_requests_car_id
ON car_transfer_requests(car_id);

CREATE INDEX idx_car_transfer_requests_requesting_user_id
ON car_transfer_requests(requesting_user_id);

CREATE INDEX idx_car_transfer_requests_token
ON car_transfer_requests(security_token);
```

These allow fast queries for:
- Finding all pending transfers
- Finding all transfers for a specific car
- Token validation

## Security Considerations

### Token Security

- **Length**: Minimum 32 bytes (64 hex characters)
- **Randomness**: Use `random_bytes()` for cryptographic strength
- **Uniqueness**: Must be unique across all requests
- **Expiration**: Recommend 7-14 day window

### Ownership Verification

Always verify current owner before allowing approval:

```php
// ✅ Always check current owner
$currentOwner = (int)$car->data()->owner_id;
if ($currentOwner !== (int)$user->data()->id) {
    die("Not authorized");  // Early exit
}
```

### Data Integrity

Use database transactions to ensure all-or-nothing updates:

```php
// ✅ Wrap in transaction
$db->beginTransaction();
try {
    // Multiple updates here
    $db->commit();
} catch (Exception $e) {
    $db->rollBack();
    throw $e;
}
```

### Audit Trail

Log all transfer actions:

```php
logger((int)$user->data()->id,
       LogCategories::LOG_CATEGORY_TRANSFER_REQUEST,
       "Requested transfer of car {$carId}");

logger((int)$user->data()->id,
       LogCategories::LOG_CATEGORY_TRANSFER_APPROVE,
       "Approved transfer of car {$carId}");
```

### System Logs

All transfer events are recorded in the System Logs view for audit compliance:

<!-- ADD IMAGE: System Logs showing transfer-related entries with Type, Note, User, Date, and Data columns -->
![System Logs - Transfer Audit Trail](https://github.com/user-attachments/assets/[ADD_ASSET_ID_HERE])

## Related Pages

- [Page Manager](Page-Manager) - Where admins review transfer requests
- [Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept) - Understanding owner vs user data
- [Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design) - Database structure
- [Page Security and Access Control](Page-Security-and-Access-Control) - Authorization patterns

---

**Last Updated**: 2026-02-03
**Applies to Versions**: v2.15.0+
**UserSpice Version**: 6.x.x

**Previous**: [Page Manager](Page-Manager) | **Home**: [Home](Home) | **Next**: [Database-Driven Menus](Database-Driven-Menus)
