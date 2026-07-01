# Development Workflow

> **Last Updated**: 2026-07-01 | **Applies to**: v2.25.3+ | **UserSpice Version**: 6.x.x

This document provides detailed development processes, patterns, and workflows for the Lotus Elan Registry application.

## 🔄 Data Flow: User Registration to Car Management

The system maintains location synchronization between user profiles and car records through the following flow:

### 1. New User Registration (`usersc/scripts/during_user_creation.php`)

- User selects location via the `LocationPicker` widget (city, state, country + coordinates)
- Coordinates come from the frontend widget via OpenStreetMap Nominatim search
- Coordinates are stored in the `profiles` table linked to the user account

### 2. Car Creation (`app/api/cars/save.php`)

- When a user creates a new car record, owner profile data is copied to the car
- Location fields copied: `city`, `state`, `country`, `lat`, `lon` (lines 167-171)
- This ensures the car initially has the same location as its owner

### 3. Car Record History (`usersc/classes/Car.php`)

- Any changes to car records trigger automatic history tracking
- Changes are recorded in the `cars_hist` table with timestamps and operation types
- History preserves audit trail of all car modifications

### 4. Owner Location Updates (`usersc/user_settings.php`)

- When an owner changes their location in user settings:
  - Profile location is updated with new coordinates from the LocationPicker widget (lines 235-245)
  - All cars owned by the user are automatically synchronized (lines 244-277)
  - Car records are updated with new location coordinates  
  - History entries are created with `LOCATION_SYNC` operation type
  - Users receive confirmation of how many cars were synchronized

## 🔌 JSON API Endpoint Flow (v2.25.3)

Every AJAX endpoint under `app/api/` follows the same request/response shape.
The client uses `ElanRegistryAPI` (a jQuery-free wrapper); the server always
responds with `{success, message, ...}` via `ApiResponse`.

```mermaid
sequenceDiagram
    participant Browser
    participant API as ElanRegistryAPI (JS)
    participant Endpoint as app/api/resource/action.php
    participant Auth as securePage or inline auth
    participant Service as Domain Service (Car, Owner, etc.)
    participant DB
    participant Response as ApiResponse

    Browser->>API: api.post(url, payload)
    API->>API: attach CSRF token
    API->>Endpoint: POST JSON + X-CSRF header
    Endpoint->>Auth: verify session + CSRF
    Auth-->>Endpoint: authenticated / 403
    Endpoint->>Endpoint: validate + sanitize input
    Endpoint->>Service: dispatch to service method
    Service->>DB: prepared statement
    DB-->>Service: rows / affected count
    Service-->>Endpoint: domain result
    Endpoint->>Response: ApiResponse::success(data) or ::error(msg)
    Response-->>API: {success, message, ...}
    API-->>Browser: promise resolves / rejects
```

**`securePage()` rules:**

- Endpoints in `app/api/contact/` **must** call `securePage()` (they submit
  user content and need session context).
- Endpoints in `app/api/cars/`, `app/api/shared/`, and `app/api/admin/`
  **must NOT** call `securePage()`; each enforces auth inline (session check,
  ownership check, or admin-only guard).

## 🏗️ File Organization Standards

### Application Structure

- Car-related pages in `/app/cars/`
- Contact pages in `/app/contact/`
- AJAX endpoints in `/app/api/` (organized by resource: `cars/`, `contact/`, `shared/`, `admin/`)
- Admin pages in `/app/admin/`
- Reusable view partials in `/app/views/` (`cars/` for car components, `email/` for transactional email templates)
- Statistics and reporting in `/app/reports/`
- Authentication handled by UserSpice in `/users/`
- Custom UserSpice modifications in `/usersc/`
- User uploads organized by car ID in `/userimages/`
- **Admin scripts**: One-time migrations in `app/admin/scripts/fix/`; repeatable maintenance scripts in `app/admin/scripts/maintenance/`

### Templates & Styling

- Uses Bootstrap 5.3.3 (self-hosted via Customizer `header.php`; jQuery loaded via `users/js/jquery.php` from CDN)
- Active template: `usersc/templates/customizer/` with `elanregistry` child theme
- Custom CSS in `usersc/templates/customizer/assets/css/`
- Custom branding assets in `usersc/templates/customizer/assets/images/` (v2.12.0+):
  - **Logo assets** (load image in the size needed, never scale):
    - `Lotus-logo-40x40.png` (3.5 KB) - Used in navigation/header
    - `Lotus-logo-3000x3000.png` (673 KB) - Source file for generating other sizes
    - `logo-72x72.png` (small logo alternate)
  - `favicon.ico` (browser tab icon)
  - **Note:** Always use right-sized images instead of loading large images and scaling via CSS
- Template system via UserSpice with custom overrides
- Card-based layout for consistent UI

### CSS Minification Workflow (v2.12.0+)

When modifying CSS, you MUST regenerate the minified version. Edit `consolidated.css` (source), generate `consolidated.min.css` (production), and commit both files.

**See [CSS_AND_ASSETS.md](CSS_AND_ASSETS.md)** for complete CSS workflow, minification steps, SRI hashes, and CDN management.

## 📧 Email Template Standards

**All email communications MUST use the professional HTML email template format established in the spam cleanup system.**

### ✅ Required Email Template Structure

```php
// Use email_body() function with dedicated template files
$template = array(
    'variable1' => $value1,
    'variable2' => $value2
);
$body = email_body('_email_template_name.php', $template);
$email_sent = email($recipient, $subject, $body, $options);
```

### Template Design Standards

**Based on `users/cron/spam_inactive_cleanup.php` HTML email template:**

- **HTML5 Doctype**: `<!DOCTYPE html>` with proper meta tags
- **Responsive Design**: Mobile-friendly with `@media` queries
- **Professional Styling**: Clean CSS with registry branding colors
  - Primary Blue: `#029acf` (headers, accents)
  - Lotus Green: `#469408` (highlights, CTAs)
  - Background: `#f4f4f4` with white content container
- **Registry Branding**: Official logo and consistent footer
- **Accessibility**: Semantic HTML structure with proper contrast
- **Content Structure**:
  - Header section with logo and title
  - Main content with clear typography
  - Professional footer with registry information

### Template File Location

- All app-domain email templates stored in `app/views/email/*.php` (v2.25.3 — moved from `usersc/views/_email_*.php`)
- Use descriptive naming: `_feedback.php`, `_member_to_owner.php`, `_transfer_request.php`
- Include proper variable escaping: `<?= htmlspecialchars($variable) ?>`

### Benefits

- ✅ **Professional Appearance** - Consistent with registry branding
- ✅ **Mobile Responsive** - Works across all email clients
- ✅ **Brand Consistency** - Matches website design language
- ✅ **Security** - Proper input sanitization and escaping

## 🛠️ Administrative Tools

### SPAM and Inactive User Cleanup System

**Issue #232** - Comprehensive automated cleanup system for maintaining database quality:

**Features:**

- **Automated SPAM Detection**: Identifies legacy data anomalies (1969 dates) and suspicious registration patterns
- **Inactive User Management**: Grace period notifications and cleanup for users with no cars after 30+ days
- **Safety Mechanisms**: Multiple percentage limits, maximum deletion counts, and dry-run testing
- **Email Integration**: Grace period notifications via UserSpice email system (supports Mailtrap.io for dev testing)
- **Comprehensive Logging**: All actions tracked via UserSpice logging system with searchable categories

### Admin Scripts — Fix and Maintenance

Admin scripts live under `app/admin/scripts/` in two subdirectories:

- **`app/admin/scripts/fix/`** — one-time migration scripts. Run once,
  then archive to `_ARCHIVE/` at the next milestone start.
- **`app/admin/scripts/maintenance/`** — repeatable maintenance scripts
  (safe to re-run against future data changes).

Both directories share the same features:

- **Run status tracking**: scripts record completion in the `fix_script_runs` table
- **Status indicators**: menu page shows ✅ for completed, ➖ for unrun
- **Last-run times**: displays when each script was last executed
- **Outline buttons**: red outline buttons for cautious execution
- **Progress reporting**: consistent progress messaging with timestamps
- **Admin-only access**: enforced by `PagePermissionClassifier` (Administrator role only, no Editor)

#### Creating a new script

1. Copy `app/admin/scripts/fix/_TEMPLATE_Fix-Script.php` as your starting point
2. Choose the right directory:
   - Migration to run once → `app/admin/scripts/fix/`
   - Repeatable maintenance → `app/admin/scripts/maintenance/`
3. Sequential numbering: `NN-Descriptive-Name.php` (e.g. `09-Cleanup-Orphan-Photos.php`)
4. Standard features included: layout, progress tracking, error handling,
   authentication, `LogCategories` logging
5. Access via the maintenance portal menu at `app/admin/maintenance.php` (renamed from `manage-maintenance.php` in v2.25.3)

## 🎨 UI/UX Standards

### Message Handling Standards

**All error and success messages MUST use the modern UserSpice session-based messaging system for consistent UX.**

#### ✅ Correct Message Pattern

```php
// Set error messages (instead of deprecated display_errors())
if (!empty($errors)) {
    foreach ($errors as $error) {
        usError($error);
    }
}

// Set success messages (instead of deprecated display_successes())  
if (!empty($successes)) {
    foreach ($successes as $success) {
        usSuccess($success);
    }
}

// Display all messages (replaces manual Bootstrap alert HTML)
sessionValMessages($errors, $successes, null);
```

#### ❌ Deprecated/Inconsistent Patterns - DO NOT USE

```php
// DEPRECATED - Do not use
display_errors($errors);
display_successes($successes);

// INCONSISTENT - Do not use custom HTML
echo '<div class="alert alert-danger">' . $error . '</div>';

// INCOMPLETE - Setting arrays without display
$errors[] = "Error message"; // Must call usError() and sessionValMessages()
```

#### Template Requirements

- ElanRegistry template includes required UserSpice message divs in `container_open.php`
- Messages appear as dismissible Bootstrap alerts with auto-timeout
- Consistent styling and accessibility across entire application

#### Message Handling Benefits

- ✅ **Consistent UX** - All messages follow same pattern
- ✅ **Framework Compliance** - Uses UserSpice intended approach  
- ✅ **Accessibility** - Proper ARIA roles and screen reader support
- ✅ **Dismissible** - Auto-timeout and close button functionality

## 🔧 Development Best Practices

### PHP 8+ Compatibility & Code Quality

The application follows modern PHP 8+ development standards with comprehensive type declarations, input validation, and secure coding practices. The Car class has been fully modernized with proper OOP patterns and all legacy issues have been resolved.

#### Recommended PHP Practices

- **Always validate inputs**: Check for null/empty before string operations
- **Use type declarations**: Add return types to all methods for better debugging
- **Handle edge cases**: Graceful degradation when data is missing
- **Log errors appropriately**: Use proper error handling instead of silent failures

### Testing Environment Setup

For Playwright browser tests that require authentication:

1. Copy `.env.local.sample` to `.env.local`
2. Set `TEST_USERNAME` and `TEST_PASSWORD` with valid test account credentials
3. Ensure `.env.local` is never committed to git (it's in `.gitignore`)

### Test Environment Setup

### Test Requirements

- **PHP 8.1+** with PHPUnit framework (8.2+ recommended for PHPUnit 12 compatibility)
- **No Database Required** - All tests use mock database system
- **File system permissions** for temporary file creation during upload tests
- **UserSpice framework** mocked for isolated testing

## 🪝 Git Hooks & Quality Gates

Pre-commit hooks enforce code quality before commits reach the repository.

### Setup (Required)

```bash
./scripts/setup-git-hooks.sh       # One-time setup
./scripts/check-hooks-status.sh    # Verify installation
```

### Pre-commit Checks

Every commit triggers a 4-step validation:

1. **PHP Coding Standards** - strict types, type declarations, PHPDoc, CSRF, SQL injection, XSS, custom exceptions
2. **Markdown Linting** - consistent formatting
3. **Regression Test Validation** - naming patterns and annotations
4. **Fast Unit Tests** (conditional) - runs when `.php`/`.json`/`phpunit.xml` modified

### Bypass

Use `git commit --no-verify` sparingly - acceptable for emergency hotfixes, non-code files, or broken hooks. Not acceptable for skipping standards during regular development.

**Troubleshooting:** See `scripts/README.md` for complete hook documentation.

## 🔐 Security & CSP Management

Content Security Policy is configured in `usersc/includes/security_headers.php`. It covers Google Services (Maps, Charts), Cloudflare (Turnstile challenges, Analytics), CDN resources, and Font services.

**Key points:**

- Gravatar disabled for CSP compliance and privacy (hook in `usersc/plugins/hooker/hooks/account_body_hook.php`)
- CSP tests: `php tests/validate-csp-policy.php` (static) and `npm run test:csp` (browser)
- When adding external resources: update `security_headers.php`, update `tests/validate-csp-policy.php`, run tests

---

**Related Documentation:**

- [CLAUDE.md](../../CLAUDE.md) - Essential development guidance
- [DEPLOYMENT.md](DEPLOYMENT.md) - Production deployment procedures
- [CODING_STANDARDS.md](CODING_STANDARDS.md) - Comprehensive coding standards
- [ENVIRONMENT.md](ENVIRONMENT.md) - Environment setup and configuration

**Last Updated**: 2026-02-02
**Applies to Versions**: v2.15.0+
**Content-Review-Status**: Needs Review

**Previous**: [Customization-and-Integration-Patterns](Customization-and-Integration-Patterns) | **Home**: [Home](Home) | **Next**: [Developer-Tools](Developer-Tools)
