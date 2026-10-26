# External Integrations and Infrastructure

Elan Registry uses external services for some tasks, such as email delivery,
map data, and hosting. The service setup can differ between test and production.

healthchecks.io monitors three scheduled jobs: the verification batch job, the
Brevo event reconciliation job, and the daily data retention purge job. Each
job pings its check after a run. If a ping
does not arrive on time, healthchecks.io sends an alert to Discord. The service
receives only the job name and run status, not personal data.

## Current integration details

The Registry repository owns service names, configuration keys, endpoints,
libraries, and scheduled jobs. See its current guides:

- [Email System](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
- [Environment](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md)
- [CSS and Assets](https://github.com/elan-registry/registry/blob/main/docs/development/CSS_AND_ASSETS.md)
- [Deployment](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)

Use [Brevo Webhook Configuration](Brevo-Webhook-Configuration) for the
external dashboard setup steps. The local repository cannot confirm whether a
production webhook is registered. Check the Brevo account for that status.

Do not copy configuration values or paths from old Wiki pages. Check the
Registry documentation and the target environment first.

---

**Last Updated**: 2026-10-25
**Content-Review-Status**: Reviewed
