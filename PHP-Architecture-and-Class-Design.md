# PHP Architecture and Class Design

Registry code extends UserSpice. The application separates framework code from
project code so maintainers can update each part with less risk.

Class names, namespaces, file paths, method signatures, and coding rules are
implementation details. The Registry repository owns those details. See its
[Classes](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md),
[Coding Standards](https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md),
and [Error Handling](https://github.com/elan-registry/registry/blob/main/docs/development/ERROR_HANDLING.md)
guides before you write or change PHP code.

The Registry's [CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md)
describes which files the project owns and which files belong to UserSpice.

---

**Last Updated**: 2026-09-27
**Content-Review-Status**: Reviewed
