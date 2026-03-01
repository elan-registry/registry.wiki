# Architecture Decision Records

This directory contains Architecture Decision Records (ADRs) for the Lotus Elan
Registry. ADRs document significant architectural decisions, their context, and
consequences.

We follow the [Michael Nygard ADR template](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

## Index

| ADR | Title | Status |
| --- | --- | --- |
| **[ADR-001](ADR-001-userspice-authentication-framework)** | Adopt UserSpice as Authentication and Authorization Framework | Accepted |
| **[ADR-002](ADR-002-denormalized-cars-table-cached-owner-data)** | Use a Denormalized Cars Table with Cached Owner Data | Accepted |
| **[ADR-003](ADR-003-database-audit-trails-triggers-history-tables)** | Implement Database Audit Trails via Triggers and History Tables | Accepted |
| **[ADR-004](ADR-004-standardize-api-architecture-pattern-a-responses)** | Standardize API Architecture: Pattern A Responses | In Review |
| **[ADR-005](ADR-005-use-encrypted-environment-variables-via-secure-env-php)** | Use Encrypted Environment Variables via SecureEnvPHP | In Review |
| **[ADR-006](ADR-006-use-database-stored-cdn-urls-for-frontend-dependencies)** | Use Database-Stored CDN URLs for Frontend Dependencies | In Review |
| **[ADR-007](ADR-007-implement-content-security-policy-and-security-headers)** | Implement Content Security Policy and Security Headers | In Review |
| **[ADR-008](ADR-008-implement-self-service-car-ownership-transfer-workflow)** | Implement Self-Service Car Ownership Transfer Workflow | In Review |
| **[ADR-009](ADR-009-use-lightweight-custom-schema-migration-runner)** | Use Lightweight Custom Schema Migration Runner | In Review |
| **[ADR-010](ADR-010-use-noowner-system-account-for-gdpr-compliant-user-deletion)** | Use noowner System Account for GDPR-Compliant User Deletion | In Review |
| **[ADR-011](ADR-011-adopt-datatables-with-server-side-processing)** | Adopt DataTables with Server-Side Processing | In Review |
| **[ADR-012](ADR-012-adopt-brevo-for-transactional-email-delivery)** | Adopt Brevo (Sendinblue) for Transactional Email Delivery | In Review |
| **[ADR-013](ADR-013-pdf-reference-library-storage)** | Store PDF Reference Library on A2 Hosting with Database-Driven Metadata | In Review |

## Statuses

- **Accepted** -- decision has been documented and is in effect
- **In Review** -- ADR written, pending review and commit
- **Planned** -- decision identified but ADR not yet written
- **Superseded** -- replaced by a newer ADR
- **Deprecated** -- no longer applicable
