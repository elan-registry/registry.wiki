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
separate grants. [SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
documents the current level table and per-level access. Keep that table with
the code because the levels can change.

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

**Page Registration**: Register every PHP page that calls `securePage()` in
UserSpice's `pages` table with its permission associations. Run
`21-Fix-Page-Permissions.php` on test, then production, to register a new page.

**USERSPICE_FUNCTIONS.md**
(https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md)
documents the signatures and usage patterns for `securePage()`, `hasPerm()`,
`isRegistryAdmin()`, and `checkMenu()`. Consult it before you build a custom
solution. Keep it current with the code. Note that
`isRegistryAdmin()` admits **both** administrators and editors — it is
`hasPerm([2, 3])`, not `hasPerm([2])`.

### Navigation

The settings flag selects file-based or database-driven navigation. See
[Navigation and Menus](Navigation-and-Menus) for details, and
[PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)
for where it fits in page load.

### UserSpice Customizations

`CLAUDE.md` lists the active template, custom-class layout, and project-owned
files. See its [Template Customization Rules](https://github.com/elan-registry/registry/blob/main/CLAUDE.md#template-customization-rules).
Project code lives in `usersc/`. UserSpice core lives in `users/` and must not
be modified directly. UserSpice checks `usersc/` first, so project overrides
take precedence.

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
[Tools](Developer-Tools) |
[Help](Troubleshooting-Guide)

**Repository**: [Elan Registry on GitHub](https://github.com/elan-registry/registry)
**Issue**: [#566 - UserSpice Framework Documentation](https://github.com/elan-registry/registry/issues/566)

---

**Last Updated**: 2026-09-05
**Applies to Versions**: v2.30.1+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — explains the access model and links to repository references for version-specific details.
