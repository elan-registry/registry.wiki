# PHP Architecture and Class Design

> **Last Updated**: 2026-08-17 | **Applies to**: v2.29.0+ | **UserSpice Version**: 6.x.x

How the application's own PHP is organized, and the conventions that decide
where a new class goes.

**Per-class reference — methods, signatures, locations — lives in the repo**,
where a refactor that changes a signature also changes the documentation:
**→ [CLASSES.md](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)**

## The two-directory rule

This is the single most important structural fact about the codebase:

```text
/users/     UserSpice core — never modify
/usersc/    Project code — everything you write
```

UserSpice checks `/usersc/` before `/users/` for templates, classes, includes
and scripts, falling back to its own when no override exists. That override
mechanism is what makes framework updates safe: upstream files can be replaced
wholesale without touching project code.

Modify a file under `/users/` and it works until the next update reverts it,
silently. Extend instead — a class in `usersc/classes/`, a hook, an include.

## Namespaces and what they mean

| Namespace | Location | Holds |
| --- | --- | --- |
| *(root)* `ElanRegistry\` | `usersc/classes/` | Entity and service classes |
| `ElanRegistry\Car\` | `usersc/classes/Car/` | Car entity, repository, validator, image processor |
| `ElanRegistry\Transfer\` | `usersc/classes/Transfer/` | Transfer repository, email service, status enum |
| `ElanRegistry\Reference\` | `usersc/classes/Reference/` | Read-only reference data (`CarModel`) |
| `ElanRegistry\Exceptions\` | `usersc/classes/Exceptions/` | 22 typed exceptions |
| `ElanRegistry\Documentation\` | `usersc/classes/Documentation/` | Doc portal templating |
| `ElanRegistry\admin\` | `usersc/classes/admin/` | Admin-only services (`BackupManager`, `PagePermissionClassifier`) |

PSR-4 maps the namespace prefix to the directory — `ElanRegistry\` is **not**
itself a folder. `ElanRegistry\Reference\CarModel` lives at
`usersc/classes/Reference/CarModel.php`, not `usersc/classes/ElanRegistry/Reference/`.

## Entity vs. repository

`Car` is a **facade over `CarRepository`**, not an alternative to it. `Car`
holds a private `CarRepository` and delegates its data access; the repository
owns the SQL.

```php
// Normal use — the entity, which delegates internally
$car = new Car($carId);
$data = $car->data();
$car->update(['body_color' => 'Blue', 'csrf' => $token]);

// Repository directly — when you need an operation the entity doesn't expose
CarRepository::updateImage($carId, $imageJson);
```

Use `Car` by default. Reach for `CarRepository` when the entity has no method
for what you need — bulk queries, image writes, operations that do not belong to
a single loaded car. **Do not** hand-write SQL against `cars` in a page; that is
what the repository exists to prevent.

The same split applies elsewhere: `CarTransferRepository` owns all SQL for
`car_transfer_requests`, and every caller goes through it.

## The conventions that matter

**Typed exceptions, not generic ones.** Every domain failure throws a class from
`ElanRegistry\Exceptions`, each carrying a user-safe message, a log category and
an HTTP status. A caller can then respond to `CarNotFoundException` differently
from `CarValidationException` without parsing strings.

**`ApiResponse` for every AJAX endpoint.** One JSON shape —
`{success, message, ...}` — consumed by one frontend client, `ElanRegistryAPI`.
Endpoints that invent their own shape break the client's error handling.

**`LogCategories` constants for every `logger()` call.** Free-text categories
cannot be filtered or audited later.

**`Input::raw()` for anything bound for the database.** UserSpice's `Input::get()`
HTML-encodes, so storing its output and rendering it later double-encodes.
Escape at the render layer with `htmlspecialchars()`, not on the way in.

**Static utility classes have no state.** `CarView` and `OwnerView` generate
HTML and touch no database; view logic and data access stay separate.

## Where to go next

| You need | Go to |
| --- | --- |
| A specific class's methods and signatures | [CLASSES.md][classes] |
| Coding standards and type requirements | [CODING_STANDARDS.md][cs] |
| Exception hierarchy and API responses | [ERROR_HANDLING.md][eh] |
| How pages initialize | [Understanding the Page Framework](Understanding-the-Page-Framework) |
| Why UserSpice at all | [ADR-001][adr1] |

[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md
[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[eh]: https://github.com/elan-registry/registry/blob/main/docs/development/ERROR_HANDLING.md
[adr1]: https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-001-userspice-authentication-framework.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — trimmed to conventions; class reference moved to CLASSES.md. Resolves the Car-vs-CarRepository contradiction against source.

**Previous**: [Database Schema and Data Model](Database-Schema-and-Data-Model) | **Home**: [Home](Home) | **Next**: [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control)
