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

Read in this order if you want the concepts before opening the code. Each page
covers the reasoning; anything a code change can falsify lives in the repository
and is linked from the page.

### 1. Vocabulary — read this first

- **[Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept)** —
  *Users* is the authentication concept, *Owners* is the registry domain concept.
  The distinction runs through every table, class and page in the codebase, and
  nothing else here reads correctly without it.

### 2. The framework you are building on

- **[UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)** —
  what UserSpice provides, so you can tell framework behaviour from registry
  behaviour

### 3. How the system is put together

- **[Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)** —
  the overview, and the map to everything below it
  - [Database Schema and Data Model](Database-Schema-and-Data-Model) — entities, and the two patterns that explain the schema
  - [PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) — where code goes and why
  - [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control) — permission levels
  - [File Storage and Image Handling](File-Storage-and-Image-Handling)
  - [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) — Cloudflare, Brevo, Maps, Turnstile
  - [Key User Flows](Key-User-Flows) — what people actually do with it

### 4. Building something

- **[Understanding the Page Framework](Understanding-the-Page-Framework)** —
  the five-part page pattern, and why the order matters
- **[Page Security and Access Control](Page-Security-and-Access-Control)** —
  the permission model in practice
- **[Page Manager](Page-Manager)** — registering a page so it is visible to the
  permission system at all
- **[Customization and Integration Patterns](Customization-and-Integration-Patterns)** —
  extending without modifying upstream UserSpice
- **[Navigation and Menus](Navigation-and-Menus)**

### 5. Working on it

- **[Development Workflow](Development-Workflow)** — milestone lifecycle and
  branching, narratively
- **[Developer Tools](Developer-Tools)** — what each quality check owns
- **[Database Migrations and Deployment](Database-Migrations-and-Deployment)** —
  how schema changes reach production

### Feature deep-dives

- **[Car Transfer System](Car-Transfer-System)** — ownership transfer end to end
- **[UserSpice Admin Dashboard](UserSpice-Admin-Dashboard)**

### Reference

- **[Troubleshooting Guide](Troubleshooting-Guide)** — setup and environment problems
- **[Architecture Decision Records](Architecture-Decision-Records)** — why each significant choice was made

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

- **Can't get it running** — [Registry Installation](Registry-Installation),
  then [Troubleshooting Guide](Troubleshooting-Guide)
- **How do I write code here** — [CODING_STANDARDS.md][cs] for the rules,
  [CLAUDE.md][claude] for conventions and commands
- **What does this function do** — [USERSPICE_FUNCTIONS.md][usf] for framework
  functions, [CLASSES.md][classes] for the registry's own
- **Why is it built this way** — [Architecture Decision Records](Architecture-Decision-Records)
- **UserSpice itself** — [UserSpice Knowledge Base](https://userspice.com/kb/)

[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[usf]: https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md
[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — reading order rebuilt against current pages
