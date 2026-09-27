# Customization and Integration Patterns

Elan Registry uses UserSpice as its application framework. The Registry adds
features for the car registry and customizes selected parts of UserSpice.

## Keep custom work separate

Keep Registry changes in project-owned files. Do not change UserSpice core
files. The Registry repository documents which files the project owns and
which files must stay unchanged. Read its
[CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)
before you change a UserSpice integration point.

## Use the current implementation guide

Class names, method names, file paths, framework versions, database fields,
and code examples can become incorrect when the application changes. The
Registry's [development documentation](https://github.com/elan-registry/registry/tree/main/docs/development)
contains the current implementation details.

Use these documents as needed:

- [Coding Standards](https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md)
  for code conventions and security requirements.
- [Classes](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
  for current application classes.
- [Database](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
  for tables, fields, and relationships.
- [UI Standards](https://github.com/elan-registry/registry/blob/main/docs/development/UI_STANDARDS.md)
  for interface changes.

Do not copy code examples from old Wiki pages. Check the current source and
Registry documentation before you make a change.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed

**Previous**: [Navigation and Menus](Navigation-and-Menus) | **Home**: [Home](Home) | **Next**: [Developer Tools](Developer-Tools)
