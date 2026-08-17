# Welcome to the Elan Registry Wiki

This wiki provides documentation for developers working with the Elan
Registry application, which uses the UserSpice authentication framework.

## What This Wiki Is For

This wiki helps you understand:

- How UserSpice integrates into Elan Registry
- Core concepts behind the architecture
- How to build features safely and securely
- Where to find answers to common problems

## For New Developers

Four documents, in this order, take an experienced developer from nothing to
productive:

1. **[README][readme]** — what the project is, the stack, and a quick start (5 min)
2. **[SYSTEM_OVERVIEW.md][overview]** — what the registry actually does, who can
   do what, and what is deliberately not built. Read before designing anything.
3. **[Registry Installation](Registry-Installation)** — get it running locally
4. **[CLAUDE.md][claude]** — conventions, commands, and the development workflow

The wiki pages below expand on step 2 for anyone who wants the concepts before
opening the code. Everything that a code change can falsify — signatures,
schemas, commands — lives in the repository, linked from each page.

[readme]: https://github.com/elan-registry/registry/blob/main/README.md
[overview]: https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md
[claude]: https://github.com/elan-registry/registry/blob/main/CLAUDE.md

## Concept Pages

**Understand First**:

- **[UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)** —
  What UserSpice is and what it provides
- **[Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)** —
  How the system is structured and how data flows
  - [Database Schema and Data Model](Database-Schema-and-Data-Model) |
    [PHP Architecture](PHP-Architecture-and-Class-Design) |
    [UserSpice Integration](UserSpice-Integration-and-Access-Control) |
    [File Storage](File-Storage-and-Image-Handling) |
    [External Integrations](External-Integrations-and-Infrastructure) |
    [User Flows](Key-User-Flows)

**Setup**:

- **[Registry-Installation](Registry-Installation)** — Installation,
  prerequisites, and initial configuration

**Learn Implementation**:

- **[Understanding the Page Framework](Understanding-the-Page-Framework)** —
  How pages initialize and how the standard pattern works
- **[Page Security and Access Control](Page-Security-and-Access-Control)** —
  Permission model and security best practices
- **[Customization and Integration Patterns](Customization-and-Integration-Patterns)** —
  How to extend the system safely
- **[Development-Patterns](Development-Patterns)** — Workflows, standards,
  and best practices

**Development Workflow**:

- **[Development Workflow](Development-Workflow)** — Milestone lifecycle,
  Claude Code commands, branching strategy, and step-by-step guide
- **[Developer-Tools](Developer-Tools)** — Static analysis and code quality
  tools

**Reference**:

- **[Quick-Reference](Quick-Reference)** — Code snippets and common patterns
- **[Troubleshooting-Guide](Troubleshooting-Guide)** — Solutions to common
  problems

## Documentation vs Repository Docs

This wiki focuses on **concepts and understanding**. For specific function
signatures and implementation details, see repository documentation:

| Need | Location | Use When |
| --- | --- | --- |
| Understanding "why" | This wiki | Learning concepts and architecture |
| **What the system does, and for whom** | [SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md) | Orienting on capabilities by role, deliberate omissions, and known gaps |
| Function signatures | [USERSPICE_FUNCTIONS.md](https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md) | Looking up how to call a function |
| Code patterns | [Customization and Integration Patterns](Customization-and-Integration-Patterns) | Implementing features |
| Database schema | [DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md) | Understanding data structure |
| Debugging issues | [PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md) | Troubleshooting initialization |
| Testing conventions | [TESTING.md](https://github.com/elan-registry/registry/blob/main/docs/testing/TESTING.md) | Understanding test tiers and UserSpice DB quirks |

## Quick Navigation

**Key Concepts**:

- [UserSpice Authentication and Permissions](UserSpice-Services-and-Core-Concepts#core-services-userspice-provides)
- [How Pages Initialize](Understanding-the-Page-Framework#the-standard-page-pattern)
- [Security Model](Page-Security-and-Access-Control#security-philosophy-defense-in-depth)
- [Where to Put Code](Customization-and-Integration-Patterns#the-philosophy-safe-customization)

**Common Tasks**:

- [Check if user is logged in](Quick-Reference#authentication-check)
- [Check user permissions](Quick-Reference#permission-check)
- [Get user data](Quick-Reference#get-user-data)
- [Protect a form with CSRF](Quick-Reference#form-with-csrf-protection)

**Troubleshooting**:

- [Page not registered error](Troubleshooting-Guide#page-not-registered-error)
- [Permission denied errors](Troubleshooting-Guide#permission-denied-on-page-you-should-have-access-to)
- [Server variables not working](Troubleshooting-Guide#server-variables-arent-working)

## Getting Help

- **Installation issues**: See [Registry-Installation](Registry-Installation)
- **How to understand UserSpice**: See
  [UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)
- **How pages work**: See
  [Understanding the Page Framework](Understanding-the-Page-Framework)
- **How to write code**: See [Development-Patterns](Development-Patterns)
- **Development workflow**: See [Development Workflow](Development-Workflow)
- **Database migrations**: See [Database Migrations and Deployment](Database-Migrations-and-Deployment)
- **Function reference**: See
  [USERSPICE_FUNCTIONS.md](https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md)
- **Official UserSpice docs**:
  [UserSpice Knowledge Base](https://userspice.com/kb/)

---

**Last Updated**: 2026-07-13 | **UserSpice Version**: 6.x.x |
**Elan Registry**: v2.26.2+ | **Content-Review-Status**: Reviewed
