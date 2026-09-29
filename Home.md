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

Read in this order to learn the concepts before you open the code. Each page
explains the reasoning and links to repository details that code changes can
affect.

### 1. Vocabulary — read this first

- **[Users, Profiles, and the Owner Concept](Users-Profiles-and-the-Owner-Concept)** —
  *Users* is the authentication concept, *Owners* is the registry domain concept.
  The distinction keeps account terms separate from registry terms.

### 2. The framework you use

- **[UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)** —
  what UserSpice provides, so you can distinguish framework behavior from
  registry behavior

### 3. How the system works

- **[Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)** —
  the overview, and the map to everything below it
  - [Database Schema and Data Model](Database-Schema-and-Data-Model) — the purpose of the car and owner data model
  - [PHP Architecture and Class Design](PHP-Architecture-and-Class-Design) — how Registry code extends UserSpice
  - [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control) — how account services and registry access relate
  - [File Storage and Image Handling](File-Storage-and-Image-Handling)
  - [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) — an overview of external services
  - [Key User Flows](Key-User-Flows) — what people actually do with it

### 4. Understand application behavior

- **[Understanding the Page Framework](Understanding-the-Page-Framework)** —
  how UserSpice prepares a request and the application checks access
- **[UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control)** —
  the permission model in practice
- **[Page Manager](Page-Manager)** — the role of page registration and access rules
- **[Customization and Integration Patterns](Customization-and-Integration-Patterns)** —
  extending without changing UserSpice core
- **[Navigation and Menus](Navigation-and-Menus)**

### 5. Working on it

- **[Development Workflow](Development-Workflow)** — the main steps in a code change
- **[Developer Tools](Developer-Tools)** — an overview of automated checks
- **[Database Migrations and Deployment](Database-Migrations-and-Deployment)** —
  how schema changes reach production

### Feature deep-dives

- **[Car Transfer System](Car-Transfer-System)** — why staff review ownership transfers
- **[UserSpice Admin Dashboard](UserSpice-Admin-Dashboard)**

### Reference

- **[Troubleshooting Guide](Troubleshooting-Guide)** — setup and environment problems
- **[Architecture Decision Records](Architecture-Decision-Records)** — the reasons for each significant choice

## Documentation vs Repository Docs

This wiki focuses on **concepts and understanding**. For specific function
signatures and implementation details, see repository documentation:

| Need | Location | Use When |
| --- | --- | --- |
| Understanding "why" | This wiki | Learning concepts and architecture |
| **What the system does, and for whom** | [SYSTEM_OVERVIEW.md](https://github.com/elan-registry/registry/blob/main/docs/development/SYSTEM_OVERVIEW.md) | Orienting on capabilities by role, deliberate omissions, and known gaps |
| Function signatures | [userspice-helper-lookup skill](https://github.com/elan-registry/registry/blob/main/.claude/skills/userspice-helper-lookup/SKILL.md) | Looking up how to call a function |
| Database schema | [DATABASE.md](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md) | Understanding data structure |
| Debugging issues | [PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md) | Troubleshooting initialization |
| Testing conventions | [TESTING.md](https://github.com/elan-registry/registry/blob/main/docs/testing/TESTING.md) | Understanding test tiers and UserSpice DB quirks |

## Quick Navigation

**Key Concepts**:

- [UserSpice Authentication and Permissions](UserSpice-Services-and-Core-Concepts)
- [How Pages Initialize](Understanding-the-Page-Framework)
- [Security Model](UserSpice-Integration-and-Access-Control)
- [Where to Put Code](Customization-and-Integration-Patterns)

**Common Tasks**:

- Use the [repository quick reference](https://github.com/elan-registry/registry/blob/main/docs/development/QUICK_REFERENCE.md) for commands and common code patterns.

**Troubleshooting**:

- [Troubleshooting Guide](Troubleshooting-Guide)

## Getting Help

- **Can't get it running** — [Registry Installation](Registry-Installation),
  then [Troubleshooting Guide](Troubleshooting-Guide)
- **How do I write code here** — [CODING_STANDARDS.md][cs] for the rules,
  [CLAUDE.md][claude] for conventions and commands
- **What does this function do** — [userspice-helper-lookup skill][usf] for framework
  functions, [CLASSES.md][classes] for the registry's own
- **Why is it built this way** — [Architecture Decision Records](Architecture-Decision-Records)
- **UserSpice itself** — [UserSpice Knowledge Base](https://userspice.com/kb/)

[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md
[usf]: https://github.com/elan-registry/registry/blob/main/.claude/skills/userspice-helper-lookup/SKILL.md
[classes]: https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
