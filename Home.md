# Welcome to the Elan Registry Wiki

This wiki provides comprehensive documentation for developers working with the Elan Registry application, which uses the UserSpice authentication framework.

## What This Wiki Is For

This wiki helps you understand:

- How UserSpice integrates into Elan Registry
- Core concepts behind the architecture
- How to build features safely and securely
- Where to find answers to common problems

## For New Developers

Start here and follow the suggested reading order below. It's designed to take you from "What is this?" through "How do I build features?"

## Recommended Reading Order

**Getting Started** (if you're setting up for the first time):

1. **[Getting-Started](Getting-Started)** - Installation, prerequisites, and setup

**Core Concepts** (understand what you're working with):
2. **[UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)** - What UserSpice provides
3. **[Elan Registry Architecture and Database Design](Elan-Registry-Architecture-and-Database-Design)** - System structure and data flow

**Implementation** (how pages work):
4. **[Understanding the Page Framework](Understanding-the-Page-Framework)** - Page initialization and patterns
5. **[Page Security and Access Control](Page-Security-and-Access-Control)** - Permissions and security

**Building Features** (how to write code):
6. **[Customization and Integration Patterns](Customization-and-Integration-Patterns)** - Safe customization practices
7. **[Development-Patterns](Development-Patterns)** - Workflows, standards, and best practices
8. **[Developer-Tools](Developer-Tools)** - Static analysis and code quality tools

**Reference** (look things up):
9. **[Quick-Reference](Quick-Reference)** - Code snippets and common patterns
10. **[Troubleshooting-Guide](Troubleshooting-Guide)** - Solutions to common problems

## Documentation vs Repository Docs

This wiki focuses on **concepts and understanding**. For specific function signatures and implementation details, see repository documentation:

| Need | Location | Use When |
| ---- | ---- | ---- |
| Understanding "why" | This wiki | Learning concepts and architecture |
| Function signatures | [USERSPICE_FUNCTIONS.md](../docs/development/USERSPICE_FUNCTIONS.md) | Looking up how to call a function |
| Code patterns | [INTEGRATION.md](../docs/development/INTEGRATION.md) | Implementing features |
| Database schema | [DATABASE.md](../docs/development/DATABASE.md) | Understanding data structure |
| Debugging issues | [PAGE_LOADING_FLOW.md](../docs/development/PAGE_LOADING_FLOW.md) | Troubleshooting initialization |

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

- **Installation issues**: See [Getting-Started](Getting-Started)
- **How to understand UserSpice**: See [UserSpice Services and Core Concepts](UserSpice-Services-and-Core-Concepts)
- **How pages work**: See [Understanding the Page Framework](Understanding-the-Page-Framework)
- **How to write code**: See [Development-Patterns](Development-Patterns)
- **Function reference**: See [USERSPICE_FUNCTIONS.md](../docs/development/USERSPICE_FUNCTIONS.md)
- **Official UserSpice docs**: [UserSpice Knowledge Base](https://userspice.com/kb/)
- **How to edit this wiki**: See [WIKI-WORKFLOW](WIKI-WORKFLOW) - Local and GitHub editing guide

---

**Last Updated**: 2026-02-02 | **UserSpice Version**: 5.3.x | **Elan Registry**: v2.13.0+
