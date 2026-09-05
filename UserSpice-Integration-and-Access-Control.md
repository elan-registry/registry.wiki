# UserSpice Integration and Access Control

> **Last Updated**: 2026-09-05 | **Applies to**: v2.30.1+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.
>
> Diagrams added: Authentication Flow, Permission Matrix

## UserSpice Integration

### Authentication and Access Control

UserSpice handles all authentication (login, registration, password reset, email verification,
TOTP/passkey support) via the `/users/` directory. The application never implements custom auth logic.

**Permission levels** are independent, non-hierarchical access categories,
not a ladder — level 2 does not imply level 1's capabilities, they are
separate grants. The current level table and per-level access are documented
in
[SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md);
this is the kind of table that changes with the code, so it lives there.

```mermaid
flowchart TD
    A["User hits page"] --> B["init.php loads"]
    B --> C["Session + auth check"]
    C --> D["loader.php runs"]
    D --> E["Template renders"]
    E --> F["securePage php_self"]
    F --> G{"Page private?"}
    G -->|No| H["Allow access"]
    G -->|Yes| I{"User logged in?"}
    I -->|No| J["Audit log + redirect to login"]
    I -->|Yes| K{"Has required permission?"}
    K -->|Yes| H
    K -->|No| L{"Master account?"}
    L -->|Yes| H
    L -->|No| M["Audit log + deny access"]
```

```mermaid
flowchart LR
    subgraph Public["Public - no login"]
        P1["Car listings"]
        P2["Factory data"]
        P3["Statistics"]
        P4["Documentation"]
    end

    subgraph User["Registered User"]
        U1["Add/edit own cars"]
        U2["Contact owners"]
        U3["Request transfers"]
        U4["Profile settings"]
    end

    subgraph Admin["Admin / Editor perm 2 and 3"]
        A1["Admin dashboard"]
        A2["Manage all cars"]
        A3["Manage owners"]
        A4["Approve transfers"]
        A5["Site settings"]
    end

    Public -.->|"login"| User
    User -.->|"isRegistryAdmin"| Admin
```

**Page Registration**: every PHP page that calls `securePage()` must be
registered in UserSpice's `pages` table with permission associations. A new
page is invisible until this runs — `21-Fix-Page-Permissions.php` on test,
then production.

**Function signatures and usage patterns** for `securePage()`, `hasPerm()`,
`isRegistryAdmin()`, and `checkMenu()` are documented in
[USERSPICE_FUNCTIONS.md](https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md) —
that page is checked before building custom solutions and is the one to keep
current. One thing worth knowing before you read it: despite the name,
`isRegistryAdmin()` admits **both** administrators and editors — it is
`hasPerm([2, 3])`, not `hasPerm([2])`.

### Navigation

Navigation can be file-based or database-driven, toggled by a settings flag.
See [Navigation and Menus](Navigation-and-Menus) for how that works today, and
[PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)
for where it fits in page load.

### UserSpice Customizations

The active template, the custom-class layout, and which upstream files are
project-owned vs. framework-only are laid out in
[CLAUDE.md's Template Customization Rules](https://github.com/elan-registry/registry/blob/main/CLAUDE.md#template-customization-rules) —
that table is the one to trust, since it is maintained alongside the code it
describes. In short: project code lives in `usersc/`, UserSpice core in
`users/` is never modified directly, and `usersc/` is checked first so
overrides survive framework updates.

---

**See also**:
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) for initialization sequence |
[Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) for page inventory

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

**Last Updated**: 2026-09-05
**Applies to Versions**: v2.30.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — trimmed the permission table, function signatures, and customizations table to links (SYSTEM_OVERVIEW.md, USERSPICE_FUNCTIONS.md, CLAUDE.md) since those change with code; fixed a dead `usersc/templates/ElanRegistry/` path (template moved to `usersc/templates/customizer/` some time ago) and a stale Bootstrap version reference
