# External Integrations and Infrastructure

> **Last Updated**: 2026-09-05 | **Applies to**: v2.29.2+ | **UserSpice Version**: 6.x.x
>
> Part of the [Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) documentation.
>
> Diagrams added: Request Flow Through Infrastructure, Location Service Integration, Email Delivery Flow

## External Integrations

```mermaid
flowchart LR
    A["User Browser"] --> B["DNS Lookup"]
    B --> C["Cloudflare Edge"]
    C --> D{"Cache Hit?"}
    D -- Yes --> E["Serve Cached Response"]
    D -- No --> F["A2 Hosting Apache"]
    F --> G[".htaccess Security Rules"]
    G --> H["PHP Application"]
    H --> I["MySQL Database"]
    I --> H
    H --> F
    F --> C
    C --> A
    E --> A
```

### Cloudflare (CDN & Analytics)

- **Purpose**: Edge caching, CDN delivery, and web analytics for global users (US, EU, AU)
- **Analytics**: Cloudflare Insights beacon (`static.cloudflareinsights.com`)
- **Configuration**: Zone-level at Cloudflare dashboard (not in codebase)
- **CSP allowances**: `script-src`, `connect-src` for Cloudflare Insights domains

### OpenStreetMap Services

| Service | API | Purpose |
| --- | --- | --- |
| Photon | `photon.komoot.io/api` | Location autocomplete search (primary) |
| Nominatim | `nominatim.openstreetmap.org` | Reverse geocoding (GPS → address) |

- **Authentication**: None required (free APIs)
- **User agent**: `ElanRegistry/2.11 (https://elanregistry.org)`
- **Rate limiting** (v2.29.2+): per-requester buckets via a `RateLimiterInterface`/
  `RateLimiterAdapter` DI seam backed by UserSpice's shared `RateLimit` engine —
  anonymous callers are bucketed per-IP instead of one shared global bucket, so
  unrelated traffic can no longer exhaust the limit for every visitor at once.
  `LocationService` accepts the rate limiter via constructor injection. Old
  `us_rate_limits` rows are purged by a repeatable admin maintenance script
  (`app/admin/scripts/maintenance/25-Cleanup-Rate-Limits.php`).
- **Caching**: 5-minute server-side cache
- **Language**: English preference for consistent results

```mermaid
sequenceDiagram
    participant B as Browser
    participant LP as LocationPicker JS
    participant API as ElanRegistryAPI
    participant LS as location-search.php
    participant SVC as LocationService
    participant P as Photon API

    B->>LP: User types location
    LP->>API: ElanRegistryAPI.post()
    API->>LS: POST with search term + CSRF
    LS->>SVC: LocationService::searchLocation()
    SVC->>SVC: Rate limit check (per-IP bucket, v2.29.2+)
    alt Cached result exists
        SVC-->>LS: Return cached results
    else No cache
        SVC->>P: GET photon.komoot.io/api
        P-->>SVC: GeoJSON features
        SVC->>SVC: Parse and cache 5min TTL
        SVC-->>LS: Return results
    end
    LS-->>API: JSON with city, state, country, lat, lon
    API-->>LP: Response data
    LP-->>B: Autocomplete dropdown
```

### Google Maps (Display Only)

- **Purpose**: Car location display on detail pages and map markers
- **API key**: Stored in `settings.elan_google_maps_key`
- **CSP allowances**: `maps.googleapis.com`, `maps.gstatic.com`

### Cloudflare Turnstile (v2.18.0+)

- **Purpose**: Bot protection on login, registration, and password-reset forms
- **Implementation**: Built into registry code via Hooker hooks in
  `usersc/plugins/hooker/hooks/` — no separate plugin required
- **Configuration**: `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY` in `.env`.
  Configure the domain allowlist in Cloudflare Dashboard → Turnstile.
- **CSP allowances**: `challenges.cloudflare.com`

### Brevo — Email

- **Plugin status**: Installed and active (UserSpice plugin)
- **Location**: `/usersc/plugins/sendinblue/`
- **API**: `https://api.brevo.com/v3/smtp/email`
- **Purpose**: Transactional email delivery (bypasses A2 Hosting SMTP blocking)
- **Reference**: ADR-012 for complete implementation plan
- **Webhook behaviour** (verified live in v2.30.0, #1871): event shape, auth
  header handling and suppression semantics are recorded in
  [EMAIL_SYSTEM.md § Brevo Webhooks — Verified Behaviour](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
- **Bidirectional (v2.30.2+)**: the integration sends email and processes
  inbound events. An inbound webhook receiver (`app/api/webhooks/brevo.php`) applies real-time
  bounce/suppression events to car records, and a nightly reconciliation job
  (plus a suppression-list sync job, both under `users/cron/`) catches events
  the webhook missed. A site-wide verification feature switch (admin-only tab)
  gates whether any of this can act on real member email — see
  [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
  and [DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
  for the event/schema detail.

### Current Email Transport

See [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
for the authoritative description of the send path, its fallback to
PHPMailer, and troubleshooting — this is config-dependent enough that
duplicating it here would drift.

```mermaid
flowchart LR
    A["Application Event<br>transfer, contact, feedback"] --> B["email helper"]
    B --> C{"Brevo override active?"}
    C -- Yes --> D["Brevo send API"]
    C -- No / fails --> E["PHPMailer via configured SMTP"]
    D --> F["Recipient"]
    E --> F
```

### Email Templates

Located in `/usersc/views/`:

| Template | Purpose |
| --- | --- |
| `_email_feedback.php` | User feedback to admin |
| `_email_transfer_request.php` | Transfer request notification to current owner |
| `_email_transfer_response.php` | Transfer response to requester |
| `_email_transfer_previous_owner.php` | Notification to previous owner after transfer |
| `_email_transfer_admin.php` | Admin notification of new transfers |
| `_email_contact_owner.php` | Owner-to-owner contact message |
| `_email_admin_contact_owner.php` | Admin-to-owner contact message |
| `_join.php` | Custom registration welcome email |

### Self-Hosted Frontend Libraries (v2.19.0+)

The project stores third-party JavaScript and CSS libraries in these directories:

- `usersc/js/` — JavaScript libraries
- `usersc/css/` — CSS libraries

The site loads libraries directly from these directories. No runtime CDN
settings are required. Dependabot tracks version updates and security alerts.

**Vendoring mechanism (v2.29.2+):** two different processes populate `usersc/js`/`usersc/css`,
depending on the library — see [ADR-017](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-017-automate-frontend-vendoring-via-npm-build-pipeline.md)
(supersedes ADR-015) for the full rationale and corrected inventory:

- **Built from npm via `scripts/build.js`** (FilePond, MapLibre GL,
  `@versatiles/style`, DataTables, Chart.js): a CI `vendor-drift` job fails the
  build if committed files differ from the output of `npm run build`. This keeps
  the declared `package.json` version aligned with the files served. That drift
  prompted ADR-017.
- **Manually replaced on a Dependabot alert** (anything not yet covered by `scripts/build.js`):
  the older ADR-015 maintenance workflow — download the patched file, replace it in `usersc/`, bump
  `package.json`, commit.

| Library | Location | Purpose |
| --- | --- | --- |
| jQuery | `users/js/jquery.php` (UserSpice-managed CDN) | UserSpice 6 dependency (cannot remove) |
| Bootstrap 5.3.8 | `users/js/`, `users/css/` (UserSpice-managed) | UI framework |
| DataTables (Core + FixedHeader + Responsive) | `usersc/js/`, `usersc/css/` (npm-vendored via `scripts/build.js`, v2.29.2+) | Server-side data tables |
| Chart.js | `usersc/js/` (npm-vendored via `scripts/build.js`, v2.29.2+) | Statistics dashboard charts |
| Font Awesome | `usersc/css/` | UI icons |
| FilePond 4.x + plugins | `usersc/js/`, `usersc/css/` | Photo upload UI |

**FilePond plugins:** image-exif-orientation, file-validate-type, file-validate-size, image-preview,
image-resize, and image-transform.

### Hosting

- **Provider**: A2 Hosting (shared hosting)
- **Constraint**: External SMTP blocked — uses local MailChannels (see ADR-012)
- **PHP**: 8.2+
- **MySQL**: 8.0+
- **Environment**: `vlucas/phpdotenv` for plaintext `.env` files (chmod 600)

### Scheduled Jobs — Cron Transport (v2.30.0)

UserSpice's Cron Manager only lists jobs. A scheduled request must call
`users/cron/cron.php` to run them. Each environment calls this endpoint every
10 minutes. Test and production use cPanel cron. The dev machine uses a
launchd agent. Each environment pins `cron_ip`. Every active job runs on each
request, so each job controls its own cadence. See
[DEPLOYMENT.md § Cron Transport](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md#cron-transport-userspice-cron-manager).

**Self-tracking jobs (v2.30.2+):** jobs built on `AbstractCronJob` register
their enabled and last-run state in the generic `er_cron_job_runs` table. The
table has one row per job, keyed by job name. An operator can pause one job
without changing UserSpice's Cron Manager. The two Brevo jobs use this pattern.
See
[CLASSES.md](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
for `CronJobGuard`/`AbstractCronJob` and
[DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
for the table schema.

### SEO & Crawler Guidance Files (v2.29.0)

Three files at the project root (`robots.txt`, `llms.txt`, `sitemap.xml`) control search engine and AI crawler access:

**`robots.txt`** — Search engine and AI crawler policy. Seventeen named AI
crawlers share one `User-agent` group. The group allows `/app/owner/cars/` and
`/docs/` under RFC 9309 longest-prefix matching. It then blocks the login-gated
`/app/owner/cars/edit.php` and `/app/owner/contact/` paths. It blocks all other
paths by default. The named crawlers include GPTBot, ClaudeBot, PerplexityBot,
anthropic-ai, and ChatGPT-User.

Standard search engines such as Googlebot and Bingbot use the generic
`User-agent: *` group. Other crawlers that are not in the AI group also use this
group. It allows most paths, but blocks sensitive paths such as `/users/` and
`/app/admin/`. The AI group, specific blocks, and default block form the first
order-dependent policy in `robots.txt`. The `RobotsTxtPolicyTest` test
(`tests/unit/system/RobotsTxtPolicyTest.php`) checks this policy. It
reimplements the longest-prefix-match algorithm.

**`llms.txt`** — An emerging AI-crawler convention
(<https://llmstxt.org>). It tells LLM tools what public content they may index
and cite. It mirrors the `robots.txt` AI crawler allowlist. It permits
`/app/owner/cars/` and `/docs/`. It blocks personal contact and edit forms. It
blocks all other paths. It provides a human-readable alternative to RFC 9309
parsing.

**`sitemap.xml`** — `app/api/shared/sitemap.php` generates this file. The
`.htaccess` RewriteRule maps the public `/sitemap.xml` URL to the file. The
sitemap combines static pages (registry index, statistics, guides, and
reference) with each car detail URL from `CarRepository::getAllForSitemap()`.
Each URL has `changefreq` and `priority` hints. Search engines use the sitemap
to optimize crawling. `SitemapService` builds it. See
PHP-Architecture-and-Class-Design.md.

**Test-environment lockdown**: `test.elanregistry.org` has no basic auth. The
`scripts/server-hooks/post-receive` hook replaces the production files on each
deploy with restrictive test files: `robots-test.txt` becomes `robots.txt` and
`llms-test.txt` becomes `llms.txt`. Both test files disallow all crawlers. The
hook stops deployment if `llms-test.txt` is missing. Cloudflare fetches
`robots.txt` directly from the origin, without Apache rewrites. A silent swap
failure would leave the test host serving permissive production crawler rules.

---

**See also**:
[File Storage and Image Handling](File-Storage-and-Image-Handling) for image serving |
[Elan Registry Architecture](Elan-Registry-Architecture-and-Database-Design) for configuration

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
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — the plugin is active. The send-path override and API key status need verification.
