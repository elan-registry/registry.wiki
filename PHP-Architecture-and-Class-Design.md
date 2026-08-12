# PHP Architecture and Class Design

> **Last Updated**: 2026-07-19 (v2.27.0) | **Applies to**: v2.27.0+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.

## Class Architecture

### Domain Classes Pattern

Elan Registry uses domain classes to encapsulate business logic. All classes are located in `/usersc/classes/`.

```mermaid
classDiagram
    namespace ElanRegistry_Car {
        class Car {
            +create(fields) bool
            +update(fields) bool
            +find(carID) bool
            +delete(reason, token) bool
            +transfer(newUserId, reason) bool
            +merge(oldCarId, reason) bool
            +getDataTablesData(request, table) array
        }
        class CarValidator
        class CarImageProcessor
        class CarRepository
        class CarVerificationManager
        class CarAdministrationService
        class CarDataTablesService
        class FactoryDataFormatter
    }

    namespace ElanRegistry_Exceptions {
        class ElanRegistryException
        class CarException
        class CarCreationException
        class CarDatabaseException
        class CarConcurrentModificationException
        class CarNotFoundException
        class CarValidationException
        class CarPermissionException
        class ImageProcessingException
        class OwnerNotFoundException
        class LocationServiceException
    }

    namespace ElanRegistry_Transfer {
        class TransferEmailService
        class CarTransferRepository
    }

    namespace ElanRegistry_Reference {
        class CarModel
    }

    namespace Standalone {
        class ApiResponse
        class LogCategories
        class CarView
        class ChassisValidator
        class Owner
        class LocationService
        class Resize
        class StatisticsDataService
        class DocumentConfig
    }

    namespace Admin {
        class BackupManager
    }

    Car --> CarValidator
    Car --> CarImageProcessor
    Car --> CarRepository
    Car --> CarVerificationManager
    Car --> CarAdministrationService
    Car --> CarDataTablesService
    Car --> FactoryDataFormatter

    ElanRegistryException <|-- CarException
    CarException <|-- CarCreationException
    CarException <|-- CarDatabaseException
    CarDatabaseException <|-- CarConcurrentModificationException
    CarException <|-- CarNotFoundException
    CarException <|-- CarValidationException
    CarException <|-- CarPermissionException
    ElanRegistryException <|-- ImageProcessingException
    ElanRegistryException <|-- OwnerNotFoundException
    ElanRegistryException <|-- LocationServiceException
```

### Car.php — Facade Class

The `Car` class (namespace `ElanRegistry\Car`) is the primary entry point for all car operations.
It delegates to specialized service classes that are lazy-loaded on demand.

```php
// Namespace: ElanRegistry\Car
class Car {
    private $_db;      // Database connection
    private $_data;    // Current object data

    public function __construct(?int $id = null) {
        $this->_db = DB::getInstance();  // Get database singleton
        if ($id) {
            $this->find($id);  // Load by ID if provided
        }
    }

    // Data access
    public function find(int $carID): bool;                          // v2.26.2+: requires int (was ?int); null branch removed
    public function exists(): bool;
    public function data(): ?object;                                  // v2.26.2+: returns ?object (was mixed)

    // CRUD operations
    public function create(array $fields): bool;
    public function update(array $fields): bool;
    public function delete(string $reason, string $token): bool;    // v2.26.2+: $token no longer nullable

    // Related data
    public function history(): ?array;
    public function factory(): ?object;
    public function images(): array;
    public function owner(): ?array;                                  // v2.26.2+: returns ?array (was array|object)

    // Image management
    public function removeImage(string $filename): bool;

    // Admin operations
    public function transfer(int $newUserId, string $reason, string $operationType): bool;
    public function merge(int $oldCarId, string $reason): bool;

    // Verification
    public function setVerificationCode(string $verificationCode): bool;
    public function markVerified(): bool;
    public function markSold(?string $soldDate): bool;
    public static function findByVerificationCode(string $verificationCode): ?Car;
    public static function findByOwner(int $ownerID): array;
    // v2.26.2+: findAll() removed — use CarRepository::findAll() directly

    // DataTables
    public function getDataTablesData(array $request, string $table): array;
}
```

**Internal Service Classes** (lazy-loaded):

| Service | Purpose |
| --- | --- |
| `Car\CarValidator` | Field validation and input sanitization |
| `Car\CarImageProcessor` | Image encoding, decoding, resizing, and storage |
| `Car\CarRepository` | Database operations via `insertCar()` and `updateCar()` methods (v2.26.2+; replaces generic `insert(string $table, ...)` and `update(string $table, ...)`); supports nested transactions via `$transactionOwner` flag (v2.25.7) |
| `Car\CarVerificationManager` | Email verification and status management |
| `Car\CarAdministrationService` | Admin operations (delete, transfer, merge) |
| `Car\CarDataTablesService` | Server-side DataTables processing for cars and factory tables |
| `Car\FactoryDataFormatter` | Factory data formatting and display |

```mermaid
flowchart TD
    CAR["Car Facade"]

    CV["CarValidator"]
    CIP["CarImageProcessor"]
    CR["CarRepository"]
    CVM["CarVerificationManager"]
    CAS["CarAdministrationService"]
    CDTS["CarDataTablesService"]
    FDF["FactoryDataFormatter"]

    CAR -->|"create, update"| CV
    CAR -->|"create, update, removeImage, find"| CIP
    CAR -->|"create, update, find, findAll, findByOwner, findByVerificationCode"| CR
    CAR -->|"setVerificationCode, markVerified, markSold"| CVM
    CAR -->|"delete, transfer, merge"| CAS
    CAR -->|"getDataTablesData"| CDTS
    CAR -->|"find suffix formatting"| FDF
```

### CarView.php — Display Utilities

Static utility class for HTML rendering of car data:

```php
class CarView {
    private const THUMBNAIL_SIZE = 100;
    private const IMAGE_SIZE_SMALL = 300;
    private const IMAGE_SIZE_MEDIUM = 768;
    private const IMAGE_SIZE_LARGE = 1024;

    public static function loadPicture(array $image, ?bool $thumbnail = null, bool $isPrimary = false): string;
    public static function displayCarousel(Car $car, ?int $instanceId = null): string;
}
```

**Note**: Image size constants are `private` — external code should not reference them directly.

### ChassisValidator.php — Chassis Number Validation

Centralized validation for all Lotus Elan chassis formats (1963-1974):

```php
class ChassisValidator {
    public function validate(string $chassis, int $year, string $model, bool $allowOverride = false): array;
    public static function getValidationRules(): array;
}
```

**Validation process** (v2.27.0+):

1. **Character-set guard** (runs before override): Only digits, letters, `/`, and `-` allowed. Invalid characters rejected immediately.
2. **Format validation**: Year and model-specific rules applied
3. **Override handling**: If validation fails and override is allowed, record as `override_used: true`

**Validation rules by era**:

- **Race Cars**: Year-specific formats (26-R-xx, 26-S2-xx)
- **Pre-1970 Production**: 4 digits numeric
- **1970 Transition**: 5 characters (legacy) or 11 characters (new format)
- **Post-1970 Production**: 11 characters (YYMMBBXXXXC format)
- **Letter Codes**: Elan (A-K excluding I), Plus2 (L, M, N)

### Owner.php — Owner Management

**Namespace**: `ElanRegistry\Owner` | **File**: `usersc/classes/Owner.php`

```php
// namespace ElanRegistry;
class Owner {
    public function __construct(?int $id = null, ?object $db = null);
    public function find(int $userId): bool;
    public function data(): ?object;
    public function exists(): bool;
    public function create(array $fields = []): bool;
    public function update(array $fields = []): bool;
    public static function searchOwners(string $searchTerm): array;
    public function syncLocationToCars(): int;
}
```

**Data Access (v2.26.2+):** `getUserWithProfile()` function was removed. For combined user+profile data, use:

```php
(new Owner($userId))->data()  // Returns object with user + profile fields
```

### ApiResponse.php — Standardized JSON Responses

Immutable fluent interface for standardized JSON responses:

```php
// Response format: {success: bool, message: string, ...optional_data}

ApiResponse::success('Car updated')
    ->withData('car_id', 42)
    ->withLogging($userId, LogCategories::LOG_CATEGORY_CAR_EDIT, 'Updated car')
    ->send();  // Sets HTTP status, sends JSON, exits

// Factory methods
ApiResponse::success(string $message): self;       // 200
ApiResponse::error(string $message, int $code): self; // 400
ApiResponse::validationError(array $errors): self;  // 422
ApiResponse::unauthorized(string $message): self;   // 401
ApiResponse::forbidden(string $message): self;      // 403
ApiResponse::notFound(string $message): self;       // 404
ApiResponse::serverError(string $message): self;    // 500
```

### Input Handling: Storage vs. Display Encoding

**IMPORTANT:** Elan Registry uses the "encode-at-output" pattern (v2.23.0+) to prevent double-encoding and data corruption.

**For database storage:**

- Use `ElanRegistry\Input::raw()` to get the value **without** HTML encoding
- This ensures text fields reach the database as plain text

**Never use `\Input::get()`** for values destined for database storage:

- UserSpice's `\Input::get()` applies `htmlspecialchars()` before returning
- This causes **double-encoding** when the value is displayed with `htmlspecialchars()` at the render layer

**At the display/render layer:**

- Apply `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')` when outputting to HTML
- This safely encodes the stored plain text once (and only once)

**Example:**

```php
// ✅ CORRECT: Storage-safe input
$name = ElanRegistry\Input::raw('name');  // "Jim's Car"
$db->query("UPDATE owners SET name = ?", [$name]);  // Stores: "Jim's Car"

// ❌ WRONG: Double-encoding risk
$name = \Input::get('name');  // "Jim's Car" → UserSpice returns "Jim&#039;s Car"
$db->query("UPDATE owners SET name = ?", [$name]);  // Stores: "Jim&#039;s Car" (bad)
// Later: echo htmlspecialchars($name) renders "Jim&#039;s Car" (mangled)

// ✅ CORRECT: Display with encoding
$car = new Car($carId);
echo htmlspecialchars($car->data()->name, ENT_QUOTES, 'UTF-8');  // "Jim's Car" rendered safely
```

See `docs/development/CODING_STANDARDS.md` for field coverage and encoding requirements.

### LogCategories.php — Logging Constants

90+ log category constants organized by group:

- **Car**: CarActions, CarCreation, CarUpdate, CarDeletion, CarMerge, CarTransfer, CarVerification, CarSold, CarErrors
- **Owner/User**: OwnerActions, UserDeletion, User, UserCreation, InactiveCleanup
- **Email**: EmailSuccess, EmailError, EmailSettings, FeedbackForm, SendinblueDebug
- **Auth**: Login, LoginFail, LoginMethod, PasskeyHandler (14+ passkey variants)
- **Password**: PasswordReset, TOTPEnforcement, TOTPError, TOTPSetup, TOTPVerification
- **Database**: DatabaseError, DatabaseMaintenance, DatabaseMigration, DatabaseOptimization
- **System**: SystemError, FileError, ValidationError, ImageRemoval, FIXScript
- **Admin**: AdminVerification, AdminAnnouncements, AdminTemplates, PagesManager, MenuManager
- **Location**: Geocode, LocationService, LocationReverse
- **Security**: Security, AccessDenied, CheckAccess, SecurePage, IPLogging
- **Backups**: BackupManager, BackupError, BackupDebug, BackupOperation

### TransferStatus.php — Transfer Status Enum (v2.26.2+)

PHP 8.1 backed enum for `car_transfer_requests.status` values:

```php
enum TransferStatus: string {
    case PENDING = 'pending';
    case APPROVED = 'approved';
    case DENIED = 'denied';
    case CANCELLED = 'cancelled';

    public function isTerminal(): bool;
}
```

**Migration:** Replaces:

- Bare string constants (`'pending'`, `'approved'`, etc.)
- `TERMINAL_STATUSES` array checks

Use `TransferStatus::PENDING->isTerminal()` instead of `in_array($status, TERMINAL_STATUSES)`.

### LocationService.php — Location Autocomplete & Geocoding

```php
class LocationService {
    public function searchLocation(string $query, int $userId, int $limit = 8): array;
    public function reverseGeocode(float $lat, float $lon, int $userId): array;
}
```

- **Primary API**: Photon (`photon.komoot.io/api`) for autocomplete
- **Fallback API**: Nominatim (`nominatim.openstreetmap.org`) for reverse geocoding
- **Rate limiting**: 10 requests/minute per user
- **Caching**: 5-minute server-side cache
- **Returns**: `{city, state, country, lat, lon}`

### StatisticsDataService.php — Analytics Data Aggregation (v2.25.7)

Service class that consolidates all statistics query logic, moved from inline queries in `app/owner/reports/statistics.php`:

```php
class StatisticsDataService {
    public function getCountryData(): array;
    public function getCountryDistribution(): array;    // Top 15 countries
    public function getUSStateDistribution(): array;    // Top 10 US states
    private function executeQuery(string $query): array;  // DB error detection helper
}
```

**Purpose**: Centralizes statistics aggregation, provides database error handling via `executeQuery()` helper which catches and detects UserSpice DB errors.

**Used by**: `app/api/shared/statistics.php` endpoint for registry analytics dashboard.

### SitemapService.php — XML Sitemap Generation (v2.29.0)

```php
class SitemapService {
    public function __construct(private CarRepository $carRepository) {}
    public function buildXml(string $baseUrl): string;
    private function writeUrl(\XMLWriter $xml, string $loc, string $changefreq, string $priority, ?string $lastmod = null): void;
}
```

**Purpose**: Builds the public `sitemap.xml` body for elanregistry.org (#1373). Combines a static page list (registry index, statistics, guides, reference) with dynamically-generated car detail URLs retrieved via `CarRepository::getAllForSitemap()`. Each URL includes `<changefreq>` and `<priority>` hints; car entries are tagged with their `lastmod` timestamp.

**Implementation**: Uses PHP's built-in `\XMLWriter` for stream-safe generation. Rewritten to via `.htaccess` from the public `/sitemap.xml` URL to `app/api/shared/sitemap.php` (`RewriteRule ^sitemap\.xml$ /app/api/shared/sitemap.php [L]`). No external XML library dependency.

**Used by**: `app/api/shared/sitemap.php` endpoint (consumed by search engines and crawlers).

### RegistrationRecoveryNotifier.php — Account Enumeration Mitigation (v2.29.0)

Injected into the registration flow (`usersc/join.php`) to send a recovery notification if an account already exists for a registration attempt email (issue #1406, closed in v2.29.0). Constructor accepts `\DB` for dependency injection.

**Key behavior**:
- **No-op on missing account**: Returns `false`, logs nothing, sends no email if the email is not registered
- **On existing account**: Generates a fresh `vericode` (mirroring `users/forgot_password.php`'s mechanism exactly for reuse of the same verification endpoint), hashes and persists it via `DB::update()`, sends a recovery notification email via the `_email_template_registration_attempt.php` template, logs success/failure via `LogCategories`
- **Failure resilience**: All failure paths (DB write, email send) are caught, logged, and swallowed — the method never throws and must never alter the observable behavior of the registration flow

**Token collision trade-off**: Reuses `users.vericode` and `vericode_expiry` columns (shared with pending email verification and `forgot_password.php` reset tokens). A registration attempt targeting an existing email (rate-limited 3/hour in `usersc/join.php`) will silently invalidate whichever link is currently outstanding for that account — deemed acceptable (self-healing, mirrors an existing risk in `forgot_password.php`) rather than adding a separate token column.

### Other Classes

| Class | Namespace | Purpose |
| --- | --- | --- |
| `AppConstants` | — | `DATETIME_FORMAT = 'Y-m-d G:i:s'` |
| `CarErrorMessages` | — | Context-specific error messages (user/admin/technical) |
| `Resize` | — | Image resizing with EXIF orientation correction and metadata stripping |
| `DocumentConfig` | `ElanRegistry\Documentation` | Document categories, metadata, and access control |
| `MarkdownParser` | `ElanRegistry\Documentation` | Markdown-to-HTML conversion with XSS protection |
| `CarModel` | `ElanRegistry\Reference` | Reference queries for `car_models` table |
| `EmailTemplate` | — | Branded HTML email layout generation |
| `TransferEmailService` | `ElanRegistry\Transfer` | Sends transfer request/response/admin/previous-owner notification emails with injectable DB and mailer dependencies (v2.25.3; unit-testable without a live DB or email server) |
| `CarTransferRepository` | `ElanRegistry\Transfer` | Data-access layer for `car_transfer_requests` — consolidates all SQL for the transfer workflow into named methods (`findById`, `findPendingById`, `findPendingWithCarById`, `hasPendingForCar`, `create`, `updateStatus`, `getPendingWithCarAndUsers`, `getTodayStatusCounts`, `countPending`). Throws `\RuntimeException` on DB error; `updateStatus()` returns `false` when no row matched (TOCTOU) vs. throws on infrastructure failure. Injectable DB for unit testing (v2.25.6). |
| `LocationGeocoder` | — | Backend geocoding via `ElanRegistryOwner::geocodeAddress()` |
| `StatisticsDataService` | — | Statistics aggregation service (v2.25.7) — consolidates registry analytics queries (country distribution, US state distribution). Used by statistics endpoint. |
| `CarShowcaseService` | `ElanRegistry\Car` | Builds the cycling homepage showcase pool. `getNewCarIds($db)` returns IDs of cars added within 90 days or among the 5 most recently registered. `buildShowcasePool($db)` returns a shuffled array of up to 12 cars (6 recent + 6 random) with valid images, each tagged `is_new` (v2.25.1). |
| `OwnerView` | — | Static utility class consolidating owner display HTML across templates. Methods: `displayName()`, `qualityBadgeClass()`, `displayQualityBadge()`, `displayQualityProgressBar()`, `displayLocation()`, `displayContactInfo()`, `displayMissingFields()`. Eliminates ~200 lines of duplicated inline HTML (v2.25.1). |
| `InputSanitizer` | — | Provides sanitization utilities for input validation and cleaning. Used alongside `Input::raw()` for comprehensive input handling. |
| `AssetVersionResolver` | `ElanRegistry` | Resolves the ASSET_VERSION cache-busting token from the VERSION file written by the post-receive deploy hook; extracted from usersc/includes/config.php (#1598). |
| `TypeHelpers` | `ElanRegistry` | Static `toInt()` helper converting database result values (PDO's inconsistent int/string returns) to a definite int; extracted from the global `dbInt()` in custom_functions.php (#1599). |
| `UploadPathGuard` | `ElanRegistry` | Static `isWithinTarget()` guard confirming a resolved car-image upload path stays within the configured upload directory (directory-traversal protection); extracted from app/api/cars/save.php (#1601). |
| `BackupManager` | — (global, in `admin/` directory) | Database backup creation and management |

### Exception Handling

Custom exceptions in namespace `ElanRegistry\Exceptions`, stored in `/usersc/classes/Exceptions/`:

- `CarNotFoundException`, `CarTransferException`, `CarPermissionException`, `CarValidationException`
- `CarConcurrentModificationException` (v2.27.0+) — thrown when compare-and-swap image updates detect concurrent modification; retriable rather than a server error
- `OwnerUpdateException`, `LocationServiceException`, `ImageProcessingException`
- And 10+ more typed exception classes

```php
try {
    $car = new Car(99999);
    if (!$car->exists()) {
        throw new CarNotFoundException('Car ID not found');
    }
} catch (CarNotFoundException $e) {
    ApiResponse::notFound('Car not found')->send();
}
```

---

## Initialization Sequence

Every page goes through this sequence. See [PAGE_LOADING_FLOW](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md) for details.

### Phase 1: UserSpice Initialization

```php
// /app/cars/details.php
require_once '../../users/init.php';
```

What the initialization chain does (`init.php` → `users/includes/loader.php` → `usersc/includes/loader.php`):

1. Configures secure session cookies
2. Starts PHP session
3. Finds application root (z_us_root.php)
4. Loads Composer PSR-4 autoloader (`vendor/autoload.php`; v2.26.2+ replaced custom autoloader)
5. Loads environment variables from `.env` (via `vlucas/phpdotenv`)
6. Connects to database
7. Initializes `$user` object
8. Loads `$settings` from database (via `users/includes/loader.php`)
9. Loads custom config (`/usersc/includes/config.php` via custom loader)
10. Loads server globals (`/usersc/includes/server_globals.php` via custom loader)
11. Initializes security headers (`/usersc/includes/security_headers.php` via loader)

**Note**: Steps 8-11 are spread across `users/includes/loader.php` (core) and `usersc/includes/loader.php` (custom extension), not directly in `init.php`.

**Available after init.php**:

```text
$db          // Database singleton
$user        // Current user (UserSpice User object)
$settings    // Application settings object (includes all elan_* fields)
$abs_us_root // Absolute filesystem path
$us_url_root // Relative URL path

// Server globals (v2.13.0+) — replace direct $_SERVER access
$scheme      // HTTP scheme (http|https)
$is_https    // Boolean HTTPS detection
$host        // HTTP host (validated, no port)
$method      // HTTP method (GET, POST, etc.)
$request_uri // Request URI (sanitized)
$current_url // Full URL (scheme://host/path?query)
$current_origin // Origin (scheme://host)
$php_self    // Current script path (for securePage)
$remote_addr // Client IP address
$referer     // HTTP referer (sanitized, CRLF-safe)
$user_agent  // User agent (max 512 chars, control chars stripped)

// PHP constants (v2.25.7+)
ASSET_VERSION  // Cache-busting version string for first-party JS/CSS assets.
               // Read from VERSION file written by post-receive deploy hook (git describe format).
               // Allow-list validated: ^[a-zA-Z0-9.\-]+$. Falls back to 'dev' when absent.
               // Applied as ?v=ASSET_VERSION to all 20 first-party .min.js/.min.css URLs.
```

### Phase 2: Template Initialization

```php
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';
```

What template prep does:

1. Initializes template system
2. Loads navigation menu
3. Prepares page metadata
4. Sets up error message displays

### Phase 3: Security Check

```php
if (!securePage($php_self)) {
    die();
}
```

What `securePage()` does:

1. Checks if user is logged in
2. Checks if page is registered in UserSpice
3. Checks if user has required permission
4. Logs denied attempts to audit table

**Must be called immediately after template prep**, before any page logic.

### Phase 4: Your Application Code

```php
// Get input safely
$carId = (int) Input::get('id');

// Load domain object
$car = new Car($carId);
$carData = $car->data();

// Check permission
if (!hasPerm([2]) && $car->data()->user_id !== (int)$user->data()->id) {
    ApiResponse::forbidden('You cannot edit this car')->send();
}

// Process form
if ($method === 'POST') {
    Token::check('edit_car');  // CSRF check
    $car->update(['body_color' => Input::sanitize('body_color')]);
    logger((int)$user->data()->id, LogCategories::LOG_CATEGORY_CAR_EDIT, "Updated car");
}
```

---

## PHP Architecture & Data Flow

### Frontend API Client (v2.12.0+)

All new AJAX endpoints use the `ElanRegistryAPI` client, loaded globally via `footer.php`:

```html
<script nonce="..." src="app/assets/js/api-client.js"></script>
```

**ElanRegistryAPI** provides:

- Automatic CSRF token extraction from DOM and injection into requests
- Fetch API with AbortController for request cancellation
- 30-second default timeout
- `{success, message, ...data}` response validation
- FormData support for file uploads
- Methods: `get()`, `post()`, `put()`, `delete()`, `cancel()`, `cancelAll()`

**NotificationHelper** provides toast notifications and validation error display.

**Error classes**: `ApiError`, `ApiValidationError` (422 with field-level errors), `ApiCancelledError`.

### Data Flow: Read Path

```mermaid
flowchart LR
    Browser["Browser"] -->|"AJAX POST + CSRF"| Endpoint["PHP Endpoint"]
    Endpoint -->|"Token::check()"| CSRF{"CSRF Valid?"}
    CSRF -->|No| Deny["ApiResponse::forbidden()"]
    CSRF -->|Yes| Class["Domain Class (Car, etc.)"]
    Class -->|"DB::getInstance()"| DB["MySQL via PDO"]
    DB -->|"Prepared Statement"| Result["Query Result"]
    Result -->|"->data()"| Process["PHP Processing"]
    Process -->|"ApiResponse::success()"| JSON["JSON Response"]
    JSON -->|"{success,message,...}"| Browser
```

### Data Flow: Write Path

```mermaid
flowchart TD
    Form["HTML Form"] -->|"POST + CSRF token"| Endpoint["PHP Action Endpoint"]
    Endpoint -->|"Token::check()"| Validate["Input Validation"]
    Validate -->|"CarValidator"| Sanitize["Input::sanitize()"]
    Sanitize -->|"Prepared Statements"| DB["MySQL INSERT/UPDATE"]
    DB -->|"Triggers fire"| Audit["cars_hist (audit trail)"]
    DB -->|Success| Log["logger() call"]
    Log --> Response["ApiResponse::success()"]
    Response -->|JSON| Browser["Browser"]
```

### Key Helper Functions

| Function | Location | Purpose |
| --- | --- | --- |
| `isRegistryAdmin($userId)` | `custom_functions.php` | Check for permission 2 or 3 |
| `getBaseUrl()` | `custom_functions.php` | Application base URL from settings |
| `getAdminEmails()` | `custom_functions.php` | Comma-separated admin email list |
| `getFeedbackEmail()` | `custom_functions.php` | Feedback recipient email |
| `currentUserId()` | `custom_functions.php` | Current logged-in user ID |

---

**See also**: [Database Schema and Data Model](Database-Schema-and-Data-Model) for table structures | [Key User Flows](Key-User-Flows) for end-to-end data paths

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
