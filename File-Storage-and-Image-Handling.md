# File Storage and Image Handling

> **Last Updated**: 2026-07-19 (v2.27.0) | **Applies to**: v2.27.0+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.
>
> Diagrams added: Image Upload Flow, Image Retrieval Flow

## Car Image Storage

Images move through a validate → resize → store pipeline: a user selects
photos in the browser, they land in a per-car temp holding area on upload,
get validated and resized on the server, and are only then promoted into the
car's permanent image directory and recorded on the car record.

**Class and constant reference lives in the repo**, where a signature change
also changes the documentation:
**→ [CLASSES.md](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)**
(`CarImageProcessor`, `CarImageRelocator`) — the exact `ELAN_IMAGE_*`
constants are checked-in PHP in `usersc/includes/config.php`.

**Frontend:** FilePond 4.x provides drag-to-reorder, thumbnail previews, EXIF
orientation correction for mobile photos, and client-side file type/size
validation before upload.

**Server-side flow:**

1. Images uploaded via multipart form POST with CSRF validation
2. Files land in a temporary per-car holding path under `userimages/`
3. `CarImageProcessor` validates the MIME type
4. Thumbnails are generated at the configured sizes
5. Images move to the car's permanent directory
6. Image metadata is stored as JSON in `cars.image`

```mermaid
flowchart TD
    A["User selects images via FilePond"] --> B["Multipart POST + CSRF token"]
    B --> C["Save endpoint receives request"]
    C --> D{"CSRF token valid?"}
    D -- Invalid --> E["Token error response"]
    D -- Valid --> F["CarImageProcessor validates MIME type"]
    F --> G["Save to per-car temp holding path"]
    G --> H["Generate thumbnails at configured sizes"]
    H --> I["Move to car's permanent image directory"]
    I --> J["Update cars.image JSON column"]
    J --> K["ApiResponse::success()"]
```

```mermaid
flowchart TD
    subgraph Direct["Direct Image Request"]
        B1["Browser requests image URL"] --> B2["Apache serves /userimages/"]
        B2 --> B3{".htaccess FilesMatch check"}
        B3 -- "jpg, png, gif, jpeg, webp" --> B4["Serve image directly via Apache"]
        B3 -- "Other extension" --> B5["403 Forbidden"]
    end

    subgraph PHP["PHP Rendering Path"]
        P1["Page PHP code"] --> P2["CarView::loadPicture()"]
        P2 --> P3["Generate img tag with srcset<br>at configured sizes"]
        P3 --> P4["Browser lazy loads responsive size"]
    end
```

**Configuration**: checked-in PHP constants in `usersc/includes/config.php`
(as of #1067 — formerly web-editable `settings` table columns; the columns
still exist but the app no longer reads them, see #1822). To change any of
these, edit `config.php` directly — there is no admin UI. The exact constant
names and current values are not yet documented in a repo reference doc;
until they are, read `config.php` directly rather than trusting a copy here.

**Serving images**:

- All images served directly from `/userimages/` via Apache
- `.htaccess` restricts to image file extensions only (jpg, gif, png, jpeg, webp)
- No PHP processing required for image delivery
- `CarView::loadPicture()` generates responsive `<img>` tags with lazy loading
- `CarView::displayCarousel()` renders Bootstrap image carousels

**Image processing features** (`Resize` class):

- EXIF orientation correction (handles all 8 rotation values)
- Metadata stripping for privacy
- PNG alpha channel preservation
- JPEG quality handling

**Filename validation** (`CarImageProcessor`, v2.27.0+): generates
cryptographically secure filenames and rejects path traversal via strict
pattern validation, with legacy-filename support kept alongside the new
format. See [CLASSES.md][classes] for the exact method signatures.

**Car merge (duplicate/consolidation)** (v2.30.1+): when an admin merges two
cars, `CarImageRelocator` moves all image files — base images and every
resized variant — from the source car's directory to the target's,
renaming on filename collision, dropping any reference whose file is
missing from disk, and rolling files back to the source directory if the
merge transaction fails. See [CLASSES.md][classes] § CarImageRelocator for
the full behavior, including the one deliberate exception (a failure of the
commit itself, after files have moved, which is left in place and logged for
manual verification rather than auto-repaired).

[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md

**Maintenance scripts**:

- `app/admin/scripts/maintenance/24-Regenerate-Optimized-Thumbnails.php` — bulk thumbnail regeneration

## PDF Library

No PDF generation library is currently installed. PDF reference library storage is planned (see ADR-013).

## Documentation System

User-facing documentation is stored as Markdown files in `/docs/` subdirectories and rendered via `guide-viewer.php`. See the [Architecture Guide](Elan-Registry-Architecture-and-Database-Design) for the full docs directory structure (reorganized in v2.18.2).

Document access control is managed via `DocumentConfig::getCategories()` which defines categories (guides, admin) with paths and permission requirements.

**User guides** (`docs/guides/`) — public, rendered via `guide-viewer.php`

**Admin docs** (`docs/admin/`) — requires admin authentication, rendered via `guide-viewer.php`

**Car owner stories** (`docs/stories/`) — listed via `docs/car-stories.php`

**Reference pages** (`docs/reference/`) — standalone PHP pages, public access

---

**See also**:
[PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) for CarImageProcessor class |
[External Integrations and Infrastructure](External-Integrations-and-Infrastructure) for Cloudflare caching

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

---

**Last Updated**: 2026-09-05
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — fixed the documented temp-upload path (was `/app/images/tmp/`, actually `userimages/{carId}/temp/`); trimmed constants/method signatures/merge detail to link to CLASSES.md, which already owns them
