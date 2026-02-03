# Linking Strategy: Wiki to Main Repository

## Problem

The wiki is a separate GitHub repository from the main Elan Registry codebase. Relative paths like `../docs/development/FILE.md` don't work:

- They work locally during development
- They fail on GitHub (wiki can't navigate up to main repo)
- They create broken links for users

## Solution: Use Absolute GitHub URLs

### Format for Development Documentation Files

```
https://github.com/unibrain1/elanregistry/blob/master/docs/development/FILENAME.md
```

**Examples**:
- `https://github.com/unibrain1/elanregistry/blob/master/docs/development/USERSPICE_FUNCTIONS.md`
- `https://github.com/unibrain1/elanregistry/blob/master/docs/development/ARCHITECTURE.md`
- `https://github.com/unibrain1/elanregistry/blob/master/docs/development/DATABASE.md`

### Format for Source Code Files

```
https://github.com/unibrain1/elanregistry/blob/master/PATH/TO/FILE.php
```

**Examples**:
- `https://github.com/unibrain1/elanregistry/blob/master/usersc/classes/Car.php`
- `https://github.com/unibrain1/elanregistry/blob/master/app/cars/details.php`

### Format for Directory Listings

```
https://github.com/unibrain1/elanregistry/tree/master/DIRECTORY/PATH
```

**Examples**:
- `https://github.com/unibrain1/elanregistry/tree/master/docs/development`
- `https://github.com/unibrain1/elanregistry/tree/master/usersc/classes`

## Markdown Link Format

Always wrap in markdown link syntax:

```markdown
[Link Text](https://github.com/unibrain1/elanregistry/blob/master/docs/development/FILENAME.md)
```

**Example**:
```markdown
See [USERSPICE_FUNCTIONS.md](https://github.com/unibrain1/elanregistry/blob/master/docs/development/USERSPICE_FUNCTIONS.md) for function signatures.
```

## When to Link to What

### Link to Wiki Pages (Internal)
- Use relative links within wiki: `[Page Name](Page-Name)`
- These work correctly because both files are in the wiki repo

### Link to Repository Documentation
- Use absolute GitHub URLs: `https://github.com/unibrain1/elanregistry/blob/master/docs/development/FILE.md`
- For detailed implementation patterns
- For function signatures
- For database schema details

### Link to Repository Source Code
- Use absolute GitHub URLs with `blob/master` path
- For specific class implementations
- For page examples
- For template references

### Link to External Resources
- Use absolute URLs
- UserSpice Knowledge Base: `https://userspice.com/kb/`
- Official documentation: Full URLs as provided

## Files to Update

The following wiki files use broken relative paths and need updating:

1. **Home.md** - Has 5 links to docs/development files
2. **Quick-Reference.md** - Has 3 links to docs/development files
3. **Page-Security-and-Access-Control.md** - Has 1 link to LOG_CATEGORIES.md
4. **Troubleshooting-Guide.md** - Has 3 links to various docs files
5. **CLAUDE.md** - Mentions the relative path strategy (needs updating)

## Implementation

Replace all instances of:
```
../docs/development/FILENAME.md
```

With:
```
https://github.com/unibrain1/elanregistry/blob/master/docs/development/FILENAME.md
```

## Benefits

✅ **Works on GitHub** - Links function correctly when users view the wiki
✅ **Works Locally** - GitHub URLs work everywhere
✅ **Consistent** - All links follow the same pattern
✅ **Clear** - Full URLs show exactly what and where you're linking to
✅ **Maintainable** - Easy to find and update links

## Exceptions

None - always use absolute GitHub URLs for main repo references. The wiki is published separately and should not assume directory structure relationships with the main repo.

---

**Created**: 2026-02-02
**Purpose**: Reference guide for proper linking between wiki and main repository
