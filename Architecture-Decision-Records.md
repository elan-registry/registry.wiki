# Architecture Decision Records

> **Last Updated**: 2026-07-01 | **Applies to**: v2.25.3+ | **UserSpice Version**: 6.x.x
**Content-Review-Status**: Needs Review — not verified against code in the 2026-08-17 pass

This directory contains Architecture Decision Records (ADRs) for the Lotus Elan
Registry. ADRs document significant architectural decisions, their context, and
consequences.

We follow the [Michael Nygard ADR template](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

ADR files live in the main repository under [`docs/development/adr/`](https://github.com/elan-registry/registry/tree/main/docs/development/adr).

## Index

| ADR | Title | Status |
| --- | --- | --- |
| **[ADR-001](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-001-userspice-authentication-framework.md)** | Adopt UserSpice as Authentication and Authorization Framework | Accepted |
| **[ADR-002](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-002-denormalized-cars-table-cached-owner-data.md)** | Use a Denormalized Cars Table with Cached Owner Data | Accepted |
| **[ADR-003](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-003-database-audit-trails-triggers-history-tables.md)** | Implement Database Audit Trails via Triggers and History Tables | Accepted |
| **[ADR-004](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-004-standardize-api-architecture-pattern-a-responses.md)** | Standardize API Architecture: Pattern A Responses | In Review |
| **[ADR-005](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-005-use-encrypted-environment-variables-via-secure-env-php.md)** | Use Encrypted Environment Variables via SecureEnvPHP | Superseded |
| **[ADR-006](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-006-use-database-stored-cdn-urls-for-frontend-dependencies.md)** | Use Database-Stored CDN URLs for Frontend Dependencies | Superseded (by ADR-015) |
| **[ADR-007](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-007-implement-content-security-policy-and-security-headers.md)** | Implement Content Security Policy and Security Headers | Accepted |
| **[ADR-008](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-008-implement-self-service-car-ownership-transfer-workflow.md)** | Implement Self-Service Car Ownership Transfer Workflow | In Review |
| **[ADR-009](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-009-use-phinx-for-database-schema-migrations.md)** | Use Phinx for Database Schema Migrations | Accepted |
| **[ADR-010](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-010-use-noowner-system-account-for-gdpr-compliant-user-deletion.md)** | Use noowner System Account for GDPR-Compliant User Deletion | In Review |
| **[ADR-011](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-011-adopt-datatables-with-server-side-processing.md)** | Adopt DataTables with Server-Side Processing | In Review |
| **[ADR-012](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-012-adopt-brevo-for-transactional-email-delivery.md)** | Adopt Brevo (Sendinblue) for Transactional Email Delivery | In Review |
| **[ADR-013](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-013-pdf-reference-library-storage.md)** | Store PDF Reference Library on A2 Hosting with Database-Driven Metadata | Superseded (by issue #715) |
| **[ADR-014](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-014-replace-secure-env-php-with-phpdotenv.md)** | Replace johnathanmiller/secure-env-php with vlucas/phpdotenv | Accepted |
| **[ADR-015](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-015-self-host-frontend-libraries.md)** | Self-Host Frontend Libraries via Source-Controlled Assets | Superseded (by ADR-017) |
| **[ADR-016](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-016-file-based-navigation-customizer-template.md)** | File-Based Navigation for Customizer Template | Accepted |
| **[ADR-017](https://github.com/elan-registry/registry/blob/main/docs/development/adr/ADR-017-automate-frontend-vendoring-via-npm-build-pipeline.md)** | Automate Frontend Vendoring via npm Build Pipeline | Accepted |

## Statuses

- **Accepted** -- decision has been documented and is in effect
- **In Review** -- ADR written, pending review and commit
- **Planned** -- decision identified but ADR not yet written
- **Superseded** -- replaced by a newer ADR
- **Deprecated** -- no longer applicable
