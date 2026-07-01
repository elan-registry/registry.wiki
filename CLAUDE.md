# CLAUDE.md - Wiki Repository Guide

This file provides context for AI coding assistants working with the Elan Registry GitHub wiki repository.

## Repository Purpose

This is the GitHub wiki for the **Elan Registry** application, a PHP application built on UserSpice for car registry management. The wiki provides comprehensive developer documentation on how to understand, build, and maintain Elan Registry using UserSpice.

## Repository Structure

```text
elanregistry.wiki/
├── Home.md                                    ← Landing page
├── WIKI-WORKFLOW.md                          ← REQUIRED: Read this for editing workflow
├──
├── Understand First (read before setup)
│   ├── UserSpice-Services-and-Core-Concepts.md
│   └── Elan-Registry-Architecture-and-Database-Design.md
├──
├── Setup (then install)
│   └── Registry-Installation.md              ← Installation & prerequisites
├──
├── Implementation Guides (learn how to build)
│   ├── Understanding-the-Page-Framework.md
│   ├── Page-Security-and-Access-Control.md
│   ├── Customization-and-Integration-Patterns.md
│   ├── Development-Patterns.md
│   └── Developer-Tools.md
├──
├── Reference (look up as needed)
│   ├── Quick-Reference.md                    ← Code snippets
│   └── Troubleshooting-Guide.md              ← Common problems
├──
├── Navigation
│   ├── _Sidebar.md                           ← Left sidebar navigation
│   └── _Footer.md                            ← Bottom footer navigation
├──
├── Legacy/Reference Files (rarely edited)
│   ├── Architecture.md                       ← Old (use new pages instead)
│   ├── Integration.md                        ← Old (use new pages instead)
│   └── Others...
```

## Key Concepts for AI Assistants

### Two-Branch Strategy

This repository uses TWO branches to separate development from published content:

| Branch | Purpose | Edit Where | Merge To |
| ---- | ---- | ---- | ---- |
| **master** | Published wiki content | Don't edit directly | N/A (pull-only) |
| **master-upload** | Development/staging | Yes, make changes here | master (when ready) |

**Important**: Always check which branch you're on with `git branch`. Work primarily on `master-upload`.

### Wiki Content Organization

The wiki is organized by **learning progression**: UNDERSTAND FIRST, then SETUP, then BUILD.

**Key Principle**: Developers must understand what they're learning about before installing or building with it.

1. **Understand First** - What UserSpice is and how Elan Registry is structured (10 minutes)
   - Core concepts, architecture, and data flow
   - Why these decisions were made

2. **Setup** - Installation and prerequisites (15 minutes)
   - Now that you understand the system, install it

3. **Implementation** - How to build features (40+ minutes)
   - Page framework, security model, and safe patterns
   - Best practices and standards

4. **Development** - Workflows, tools, and quality (20+ minutes)
   - Development patterns, code quality tools, standards

5. **Reference** - Look-up resources (as-needed)
   - Code snippets, troubleshooting, quick reference

Each page includes:

- Clear navigation links (Previous | Home | Next)
- Metadata footer with Last Updated date, versions, and branch info
- Cross-references to related pages
- Code examples marked with ✅ (correct) or ❌ (incorrect)

### Writing Style

All wiki pages follow these conventions:

- **Tone**: Conversational, developer-friendly, not academic
- **Structure**: Problem-solution, not theory-first
- **Examples**: Practical, copy-pasteable code with explanations
- **Terminology**:
  - **Users** = UserSpice authentication context (users table, sessions)
  - **Owners** = Elan Registry business domain (car ownership, profiles)
- **Headers**: Use H2 (##) for major sections, H3 (###) for subsections
- **Code blocks**: Specify language (```php,```html, ```sql)
- **Tables**: Use simple format with pipes and dashes

### Markdown Standards

All files must:

- Use clean markdown with proper formatting
- Pass markdown linting (no extra blank lines, table alignment, etc.)
- Include proper footer metadata:

  ```markdown
  ---

  **Last Updated**: YYYY-MM-DD
  **Applies to Versions**: vX.X.X - vX.X.x
  **UserSpice Version**: 6.x.x
  **Content-Review-Status**: Reviewed

  **Previous**: [Page Name](Page-Name) | **Home**: [Home](Home) | **Next**: [Page Name](Page-Name)
  ```

  **Content-Review-Status** indicates whether the page content has been reviewed by the wiki maintainer:
  - `Reviewed`: Content has been reviewed and approved
  - `Needs Review`: Content needs human review (AI-generated or modified)

  Format/structure changes don't affect review status. Only substantive content changes reset status to "Needs Review".

- End with a single newline character (no extra blank lines at end)

## Common Tasks for AI Assistants

### Task: Add New Documentation

1. **Read existing pages** to understand style and structure
2. **Read WIKI-WORKFLOW.md** for the editing process
3. **Check sidebar** (_Sidebar.md) to find appropriate section
4. **Create page locally** on `master-upload` branch
5. **Follow style** from similar pages
6. **Include navigation** footer linking to previous/next pages
7. **Update sidebar** to reference new page
8. **Test links** to ensure they work
9. **Commit with clear message** explaining the addition
10. **Request review** before merging to master

### Task: Update Existing Documentation

1. **Checkout master-upload**: `git checkout master-upload`
2. **Pull latest**: `git pull origin master-upload`
3. **Make changes locally**
4. **Maintain style consistency** with existing content
5. **Update Last Updated date** in metadata
6. **Verify links still work**
7. **Commit changes**
8. **Merge to master** when ready: `git merge master` then `git push origin master`

### Task: Fix Merge Conflicts

See WIKI-WORKFLOW.md section "Synchronization Strategy" for detailed steps. Common approach:

1. `git pull origin master` to get remote changes
2. Resolve conflicts in affected files
3. `git add <files>` and `git commit`
4. `git push origin master`

### Task: Pull GitHub Web Edits

When others edit directly on GitHub wiki:

1. `git checkout master`
2. `git pull origin master`
3. `git checkout master-upload`
4. `git merge master` (to incorporate changes)
5. Continue work

## Critical Rules ⚠️

**DO:**

- ✅ Always work on `master-upload` for development
- ✅ Pull before pushing: `git pull origin master-upload`
- ✅ Review changes before merging: `git diff master master-upload`
- ✅ Use clear, descriptive commit messages
- ✅ Test markdown formatting before committing
- ✅ Update navigation links when adding pages
- ✅ Read WIKI-WORKFLOW.md for complex operations
- ✅ Keep both branches in sync regularly

**DON'T:**

- ❌ Never force-push to master
- ❌ Never edit master directly (it's published)
- ❌ Don't skip the workflow in WIKI-WORKFLOW.md for complex changes
- ❌ Don't commit meta-files or summary docs (only content pages)
- ❌ Don't leave uncommitted changes on master
- ❌ Don't merge without reviewing changes first

## Files AI Assistants Should Know About

| File | Purpose | Edit? | Notes |
| ---- | ---- | ---- | ---- |
| WIKI-WORKFLOW.md | Workflow guide | Read only | REQUIRED READING before editing |
| Home.md | Landing page | Yes | Keep concise; use for navigation |
| _Sidebar.md | Left navigation | Yes | Update when adding pages |
| _Footer.md | Bottom navigation | Yes | Update when adding pages |
| Quick-Reference.md | Code snippets | Yes | Organized by task, copy-pasteable |
| Troubleshooting-Guide.md | Problem solutions | Yes | Add new issues as discovered |

## Branching Commands Reference

```bash
# Check current branch
git branch

# Switch to development branch
git checkout master-upload

# Pull latest changes
git pull origin master-upload

# Make changes, then commit
git add .
git commit -m "Descriptive message"

# Before pushing, pull again to check for conflicts
git pull origin master-upload

# Push changes
git push origin master-upload

# When ready to publish, merge to master
git checkout master
git pull origin master
git merge master-upload
git push origin master
```

## Conflict Resolution Quick Reference

When `git pull` shows merge conflicts:

```bash
# See which files have conflicts
git status

# Edit the files to resolve conflicts
# Look for <<<<<<, ======, >>>>>>

# After resolving manually:
git add <resolved-files>
git commit -m "Resolve merge conflicts"
git push
```

See WIKI-WORKFLOW.md for detailed conflict resolution procedures.

## Integration with Main Repository

This wiki documents the **main Elan Registry repository** at [https://github.com/unibrain1/elanregistry](https://github.com/unibrain1/elanregistry)

### Linking to Main Repository Code

The wiki is a separate GitHub repository, so relative paths don't work. **Always use absolute GitHub URLs** when linking to main repo files:

**Development documentation**:

```text
https://github.com/unibrain1/elanregistry/blob/master/docs/development/FILENAME.md
```

**Source code files**:

```text
https://github.com/unibrain1/elanregistry/blob/master/path/to/file.php
```

**Directory listings**:

```text
https://github.com/unibrain1/elanregistry/tree/master/directory/path
```

**Markdown format**:

```markdown
[Link Text](https://github.com/unibrain1/elanregistry/blob/master/docs/development/USERSPICE_FUNCTIONS.md)
```

**Example**: [USERSPICE_FUNCTIONS.md](https://github.com/unibrain1/elanregistry/blob/master/docs/development/USERSPICE_FUNCTIONS.md) for function signatures.

## AI Assistant Context

This wiki is intended for:

- **Human developers** learning Elan Registry and UserSpice
- **AI coding assistants** (like Claude) helping developers understand and modify code
- **Onboarding** new team members

When helping developers, refer to relevant wiki pages as primary learning resources. Use wiki examples as patterns for new code.

## Last Updated

- **Created**: 2026-02-02
- **Last Updated**: 2026-02-02
- **Applies to**: Elan Registry v2.15.0+, UserSpice 6.x.x
- **Wiki Version**: 11 pages, comprehensive documentation
