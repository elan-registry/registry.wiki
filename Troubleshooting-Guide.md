# Troubleshooting Guide

Start with the symptom. Check the relevant Registry guide before you change
configuration or code.

## Installation and environment

Check the Registry's [Environment](https://github.com/elan-registry/registry/blob/main/docs/development/ENVIRONMENT.md)
and [Deployment](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)
guides for current setup steps. These guides own environment variables,
database setup, migrations, and deploy behavior.

## Access and page behavior

Check the Registry's [Page Loading Flow](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)
for current request and access behavior. Check the [System Overview](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md)
to see whether a feature is available, incomplete, or disabled.

## Code and test failures

Check the Registry's [Error Handling](https://github.com/elan-registry/registry/blob/main/docs/development/ERROR_HANDLING.md),
[Testing Strategy](https://github.com/elan-registry/registry/blob/main/docs/development/TESTING_STRATEGY.md),
and [Coding Standards](https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md)
guides. They contain the current error, test, and code requirements.

Record the error message and the action that caused it. Do not include
passwords, tokens, or other secrets in a report.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
