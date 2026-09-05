# File Storage and Image Handling

> **Last Updated**: 2026-07-19 (v2.27.0) | **Applies to**: v2.27.0+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.
>
> Diagrams added: Image Upload Flow, Image Retrieval Flow

## Car Image Storage

**Upload directory**: `/userimages/{carId}/` (configurable via `elan_image_dir` setting)

**Upload handling** (`/app/api/cars/save.php` — called from `app/cars/form.php` via `ElanRegistryAPI`; v2.25.3 consolidated all car action endpoints under `app/api/cars/`):

**Frontend:** FilePond 4.x (replaces Dropzone 5.7.6 + jQuery UI Sortable since v2.19.0). FilePond provides
drag-to-reorder, thumbnail previews, EXIF orientation correction for mobile photos, and client-side
file type/size validation. Images are resized client-side to `elan_image_display_max_size` before upload.

**Server-side flow:**

1. Images uploaded via multipart form POST with CSRF validation
2. Files temporarily stored in `/app/images/tmp/`
3. `CarImageProcessor` validates MIME type (`exif_imagetype()`, `mime_content_type()`)
4. `Resize` class generates responsive thumbnails at configurable sizes
5. Images moved to permanent location: `/userimages/{carId}/`
6. Image metadata stored as JSON in `cars.image` column

```mermaid
flowchart TD
    A["User selects images via FilePond"] --> B["Multipart POST + CSRF token"]
    B --> C["actions/edit.php receives request"]
    C --> D{"Token::check()"}
    D -- Invalid --> E["Token error response"]
    D -- Valid --> F["CarImageProcessor validates MIME type"]
    F --> G["Save to /app/images/tmp/"]
    G --> H["Resize generates thumbnails<br>100, 300, 768, 1024px"]
    H --> I["Store in /userimages/carId/"]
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
        P2 --> P3["Generate img tag with srcset<br>100w, 300w, 768w, 1024w"]
        P3 --> P4["Browser lazy loads responsive size"]
    end
```

**Configuration** (checked-in PHP constants in `usersc/includes/config.php`
as of #1067 — formerly web-editable `settings` table columns; the columns
still exist but the app no longer reads them, see #1822):

| Constant | Value | Purpose |
| --- | --- | --- |
| `ELAN_IMAGE_MAX` | 6 | Maximum images per car |
| `ELAN_IMAGE_UPLOAD_MAX_SIZE` | 3.0 MB | Maximum upload file size |
| `ELAN_IMAGE_DISPLAY_MAX_SIZE` | 2048 px | Maximum display resolution |
| `ELAN_IMAGE_THUMBNAIL_SIZES` | 100,300,768,1024,2048 | Thumbnail sizes generated |

To change any of these, edit `config.php` directly — there is no admin UI.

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

**Filename validation** (`CarImageProcessor` class, v2.27.0+):

- `generateSecureFilename(string $ext): string` — generates cryptographically secure filenames in format `img_[32 hex chars].[ext]`
- `isValidFilename(string $filename): bool` — validates strict format: `img_[32hex].(jpg|png|gif|webp)`; path traversal rejected via pattern anchoring
- `isSafeFilename(string $filename): bool` — legacy support; allows historical filenames while rejecting path traversal and unsafe characters via allowlist: `[\w\-.]+`

**Car merge (duplicate/consolidation)** (v2.30.1+):

When an admin merges two cars, the `CarImageRelocator` class moves all image files
from the source car's directory (`userimages/{sourceId}/`) to the target car's
directory (`userimages/{targetId}/`):

- Every base filename and its associated resized variants (`-resized-100`, `-resized-300`,
  `-resized-768`, `-resized-1024`, `-resized-2048`) are moved together as a unit.
  Variants are matched by shape rather than by the configured size list, so
  older cars holding variants at sizes no longer generated move too
- If a filename collision occurs (both cars have an image with the same name),
  the incoming file is renamed via `CarImageProcessor::generateSecureFilename()`
  to a unique name, preserving the existing target file. All of that base's
  variants are renamed to match the new stem. A legacy `.jpeg` file is renamed
  to `.jpg` (its contents are unchanged)
- The target car's `cars.image` JSON column is updated with target's original
  filenames first, followed by source's (post-rename) filenames appended, so
  the surviving car's primary (first) image — its card thumbnail — is unchanged
- A filename listed in the source car's `cars.image` whose file is missing from
  disk is dropped rather than carried onto the surviving car, so a merge never
  transplants a dangling reference
- The source car's image directory is removed after all files are relocated,
  unless it still holds files the merge did not know about
- If the merge fails for any reason, all moved files are moved back to the
  source directory before the transaction rolls back. The exception is a
  failure of the commit itself: the database state is then indeterminate, so
  the files are deliberately left in place and the condition is logged under
  `LOG_CATEGORY_FILE_ERROR` for manual verification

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

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review — not verified against code in the 2026-08-17 pass
