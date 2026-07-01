# Elan Registry Wiki Workflow Guide

**Last Updated**: 2026-02-02 | **Created by**: Documentation Team

## Table of Contents

1. [Overview](#overview)
2. [Branch Strategy](#branch-strategy)
3. [Local Editing Workflow](#local-editing-workflow)
4. [GitHub Web Editing Workflow](#github-web-editing-workflow)
5. [Synchronization Strategy](#synchronization-strategy)
6. [Decision Tree](#decision-tree)
7. [Common Scenarios](#common-scenarios)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)
10. [Git Commands Reference](#git-commands-reference)
11. [Visual Diagrams](#visual-diagrams)

---

## Overview

The Elan Registry wiki uses a dual-branch strategy to support both local development work and quick web-based edits. This workflow ensures all changes flow through Git and are tracked, while providing flexibility for different editing styles.

### Purpose

This guide enables developers to:

- Edit wiki content locally using their preferred tools
- Make quick corrections directly on GitHub when needed
- Keep changes synchronized between local and GitHub versions
- Resolve conflicts when both local and web edits occur simultaneously
- Maintain a clean, organized commit history

### When to Use Each Method

**Use Local Editing (master-upload branch) when:**

- Making substantial additions or refactoring entire pages
- Coordinating changes across multiple pages
- Testing changes before publishing
- Working on major structural improvements
- Planning to review and approve before merging to master

**Use GitHub Web Editing (master branch) when:**

- Fixing typos or minor spelling errors
- Adding quick clarifications or notes
- Making single-line fixes that don't need review
- Working from a browser with no local setup available
- Responding to urgent issues that need immediate correction

### The Two-Branch Strategy

The wiki uses two main branches:

| Branch | Purpose | Audience | Displayed |
| -------- | --------- | ---------- | ----------- |
| `master` | Published wiki (live, read-only edits) | End users viewing the wiki | Yes |
| `master-upload` | Development/staging branch | Developers working on content | No |

**GitHub wiki automatically displays the `master` branch.** Changes to `master-upload` do not appear in the wiki until merged to `master`.

---

## Branch Strategy

### Understanding the Branches

```text
Remote Repository (GitHub)
├── origin/master          [Published - what users see]
├── origin/master-upload   [Development - where work happens]
└── origin/main            [Backup/archive]

Local Repository
├── master                 [mirrors origin/master]
├── master-upload          [mirrors origin/master-upload]
└── main                   [backup/archive]
```

### Branch Rules

| Rule | Details |
| ------ | --------- |
| **Only edit master-upload locally** | Never commit direct edits to master locally. Master receives changes only through reviewed merges. |
| **Only merge master-upload → master after review** | Ensure changes are appropriate before publishing. |
| **GitHub web edits go directly to master** | Expect these when using the GitHub UI. Pull them back to master-upload to avoid divergence. |
| **Keep branches roughly in sync** | Regular pulling and merging prevent large divergences. |

---

## Local Editing Workflow

Use this workflow when making substantial changes to the wiki content.

### Prerequisites

- Git installed and configured (`git config user.name` and `git config user.email`)
- Repository cloned: `/Users/jimboone/Documents/Developer/Web/elan-registry-wiki`
- Current branch awareness (use `git branch` to check)

### Step-by-Step: Making Local Changes

#### Step 1: Ensure You're on the Right Branch

```bash
# Check your current branch
git branch

# Output should show * next to master-upload:
#   main
#   master
# * master-upload
```

**If you're on master, switch immediately:**

```bash
git checkout master-upload
```

#### Step 2: Pull Latest Changes

Always pull before starting work to prevent stale edits:

```bash
# Pull the latest version of master-upload
git pull origin master-upload

# Verify master is also up to date
git fetch origin master
```

This prevents conflicts when you push later.

#### Step 3: Create/Edit Wiki Pages

Edit markdown files in your preferred editor (VS Code, Sublime Text, etc.).

**Files to edit:**

- Documentation pages (e.g., `Registry-Installation.md`, `Architecture.md`)
- Navigation files: `_Sidebar.md`, `_Footer.md`, `Home.md`

### Example: Adding a new section to Registry-Installation.md

```bash
# Open in VS Code
code /Users/jimboone/Documents/Developer/Web/elan-registry-wiki/Registry-Installation.md

# Or any editor:
nano Registry-Installation.md
```

**When editing, remember:**

- Keep markdown formatting consistent with existing files
- Update table of contents if adding major sections
- Cross-reference related pages
- Update `Last Updated` dates in section headers
- Use relative links: `[Link Text](Page-Name)` not full URLs

#### Step 4: Check Your Changes

Before committing, review what you've changed:

```bash
# See which files changed
git status

# See the exact changes (by file)
git diff Registry-Installation.md

# See all changes
git diff
```

**Expected output format:**

```text
Modified: Registry-Installation.md
Modified: _Sidebar.md
Untracked: new-page.md
```

#### Step 5: Stage Changes

Add specific files you've changed (not `git add -A` unless certain):

```bash
# Stage specific files
git add Registry-Installation.md _Sidebar.md

# Verify staging
git status

# Output should show:
# Changes to be committed:
#   modified: Registry-Installation.md
#   modified: _Sidebar.md
```

**WARNING**: Never use `git add .` without checking what it adds. This can accidentally commit `.env` files or other sensitive content.

#### Step 6: Commit with a Clear Message

Write clear, descriptive commit messages following this format:

```text
[Type] Brief description

Longer explanation if needed (optional)

Type can be: Add, Update, Fix, Refactor, Clarify
```

**Examples:**

✅ **Good commit messages:**

```bash
git commit -m "Add UserSpice integration troubleshooting section to Registry-Installation"

git commit -m "Clarify page initialization flow in Understanding-the-Page-Framework"

git commit -m "Fix typo in Customization-and-Integration-Patterns"
```

❌ **Poor commit messages:**

```bash
git commit -m "updates"          # Too vague
git commit -m "stuff"             # No detail
git commit -m "Fixed bugs"        # Which bugs?
```

#### Step 7: Push to master-upload

Push your commits to the staging branch:

```bash
# Push to master-upload
git push origin master-upload

# Verify the push succeeded (output should show branch updated)
```

**What this does:**

- Uploads your changes to GitHub's `master-upload` branch
- Makes changes visible to other team members
- Does NOT publish changes to the wiki (master branch only)

#### Step 8: Request Review (If Team Process)

If your team uses pull request reviews:

1. Go to the repository on GitHub
2. Create a pull request from `master-upload` to `master`
3. Add description of changes
4. Request review from team members
5. Wait for approval before merging

#### Step 9: Merge to master (After Approval)

Once approved, merge to master to publish:

```bash
# Switch to master
git checkout master

# Pull latest (in case others merged while you reviewed)
git pull origin master

# Merge master-upload into master
git merge master-upload

# Push the merge to publish
git push origin master
```

**Verify the merge:**

- Go to GitHub wiki and refresh - your changes should appear
- Check the commit history shows your changes on master

---

## GitHub Web Editing Workflow

Use this workflow for quick fixes directly on GitHub.

### When to Use Web Editing

✅ **Good use cases:**

- Single typo fixes ("occured" → "occurred")
- Minor clarification additions
- Quick note updates
- Formatting fixes
- One-liner improvements

❌ **Avoid for:**

- Multi-file refactoring
- Adding large new sections
- Structural changes
- Coordinating changes across pages

### Step-by-Step: Making Web Edits

#### Step 1: Navigate to the Page on GitHub

1. Go to: `https://github.com/unibrain1/elanregistry/tree/master`
2. Find the wiki page you want to edit (e.g., `Registry-Installation.md`)
3. Click the file to open it

#### Step 2: Edit the File

1. Click the **Edit** button (pencil icon) in the top right
2. Make your changes directly in the browser editor
3. **Important**: Ensure you're editing the `master` branch (dropdown shows "master")

#### Step 3: Write a Commit Message

At the bottom of the page:

1. Add a commit message describing the change
2. Leave "Commit directly to the master branch" selected
3. Click **Commit changes**

**Commit message examples:**

```text
Fix typo in Registry-Installation.md: "occured" → "occurred"

Clarify UserSpice integration step in Architecture page

Update version number in Home.md footer
```

#### Step 4: Pull Changes to Your Local Repository

After making a web edit, pull it back to your local repository:

```bash
# Make sure you're on master-upload
git checkout master-upload

# Pull the latest changes from master
git pull origin master

# Optional: Merge master into master-upload to stay in sync
git merge master
```

This ensures your local copy matches what's on GitHub.

---

## Synchronization Strategy

The key to avoiding conflicts is keeping the branches synchronized. Use this strategy consistently.

### Regular Sync Routine

**Frequency**: Every time you start editing (minimum daily if actively editing)

#### Daily Sync Checklist

```bash
# 1. Check your current branch
git branch

# 2. Pull latest from both branches
git checkout master-upload
git pull origin master-upload
git pull origin master

# 3. Merge master into master-upload to stay current
git merge master --no-edit

# If there are conflicts, resolve them (see "Handling Merge Conflicts" below)
```

This ensures your development branch has all published changes.

#### Before Pushing Workflow

Always pull before you push:

```bash
# 1. On master-upload, make your commits
git add your-files.md
git commit -m "Your message"

# 2. Pull latest changes from remote
git pull origin master-upload

# 3. Resolve any conflicts (if they exist)
# 4. Then push
git push origin master-upload
```

This prevents "rejected" push errors.

### Handling Merge Conflicts

Merge conflicts occur when the same file is edited in two places. This is normal and resolvable.

#### Understanding Conflict Markers

When Git encounters a conflict, it marks it in the file:

```markdown
<<<<<<< HEAD (master-upload)
Your version of the text
=======
The conflicting version
>>>>>>> branch-name
```

**What this means:**

- `<<<<<<< HEAD` - Your current version (master-upload)
- `=======` - The divider
- `>>>>>>> branch-name` - The incoming version (from master)

#### Resolving a Conflict: Step-by-Step

**Scenario**: You're merging master into master-upload and there's a conflict.

```bash
# 1. Start the merge
git merge master

# 2. Git reports conflict in Home.md
# Conflict in Home.md
# CONFLICT (content): Merge conflict in Home.md
# ...
```

### Step 1: Open the conflicting file

```bash
code Home.md
```

### Step 2: Find the conflict markers

Example conflicting section:

```markdown
## Welcome Section

<<<<<<< HEAD
This is the development version with new content.
Added details about the workflow.
=======
This is the published version from master.
>>>>>>> master
```

### Step 3: Decide how to resolve

You have three choices:

| Choice | Action | When to Use |
| -------- | -------- | ----------- |
| **Keep your version** | Delete the master version and markers | Your edits are correct |
| **Keep their version** | Delete your version and markers | Master's changes are better |
| **Combine both** | Keep both, remove markers, reorganize | Both changes are valuable |

### Example: Combining both versions

```markdown
## Welcome Section

This is the development version with new content.
Added details about the workflow.

This is the published version from master.
```

Then remove the conflict markers:

- Delete `<<<<<<< HEAD`
- Delete `=======`
- Delete `>>>>>>> master`

### Step 4: Stage the resolved file

```bash
# After editing, stage the file
git add Home.md

# Verify resolution
git status

# Output should show:
# Home.md both modified
# ...
# (use "git add/rm <file>..." as appropriate to mark resolution)
```

### Step 5: Complete the merge

```bash
# Finish the merge
git commit -m "Resolve merge conflict in Home.md between master-upload and master"

# Push the result
git push origin master-upload
```

#### Conflict Resolution Decision Framework

**Choose "Keep master" (incoming) when:**

- Master has bug fixes you don't have
- Master has published content corrections
- Master is more recent and canonical

**Choose "Keep master-upload" (yours) when:**

- You have new documented features
- Master-upload is more current and tested
- Your version is correct and complete

**Choose "Combine" when:**

- Both branches add non-overlapping content
- One adds new sections, the other fixes existing ones
- The changes are complementary

### Emergency Conflict Resolution

If conflicts are complex, you can resolve by abandoning one side:

```bash
# If you want to completely discard your local changes and use master:
git merge --abort
git checkout master
git checkout -b master-upload

# This resets master-upload to match master exactly

# Then manually add back your changes on top
```

### Force Resolution (Use Carefully)

**WARNING**: Only use these commands when absolutely necessary. They can destroy work.

```bash
# Accept all changes from their version (master)
git merge --strategy-option=theirs master

# Accept all changes from your version (HEAD)
git merge --strategy-option=ours master
```

**When to use:**

- You've accidentally committed to the wrong branch
- The other version is completely invalid
- You have explicit team approval to force a resolution

**Better alternative**: Usually better to manually resolve and understand what you're keeping.

---

## Decision Tree

Use this decision tree to choose the right workflow for your situation.

### "Should I use local editing or web editing?"

```text
START: Do you need to edit the wiki?
│
├─ Is it a QUICK FIX (typo, single line)?
│  ├─ YES → Use GitHub Web Editing (see section 4)
│  └─ NO → Continue
│
├─ Is it MULTIPLE FILES or STRUCTURAL CHANGE?
│  ├─ YES → Use Local Editing (see section 3)
│  └─ NO → Continue
│
├─ Do you have TIME TO TEST before publishing?
│  ├─ YES → Use Local Editing (master-upload branch)
│  └─ NO (URGENT) → Use GitHub Web Editing (master branch)
│
└─ DEFAULT → Use Local Editing
```

### "What branch should I be on?"

```text
START: Which task are you doing?
│
├─ Editing wiki content locally?
│  └─ Branch: master-upload
│
├─ Making quick fixes on GitHub?
│  └─ Branch: master
│
├─ Just checking the repo or reading history?
│  └─ Branch: doesn't matter (usually master)
│
└─ Pushing changes?
   ├─ Did you edit locally? → Push to master-upload
   └─ Did you edit on GitHub? → Master (automatic)
```

### "How do I handle a merge conflict?"

```text
START: You got a merge conflict error
│
├─ Step 1: Understand what happened
│  └─ Run: git status
│
├─ Step 2: Open the conflicting file(s)
│  └─ Look for <<<<<<< ======= >>>>>>> markers
│
├─ Step 3: Decide which version to keep
│  ├─ Keep your version → Delete "their" section
│  ├─ Keep their version → Delete "your" section
│  └─ Combine both → Keep both, remove markers
│
├─ Step 4: Remove conflict markers
│  └─ Delete all <<<<, =====, >>>> lines
│
├─ Step 5: Stage and commit
│  ├─ Run: git add <file>
│  └─ Run: git commit -m "Resolve merge conflict in <file>"
│
└─ Step 6: Continue with merge
   └─ Run: git push origin master-upload
```

---

## Common Scenarios

These scenarios show real-world situations and how to handle them.

### Scenario A: You're Working Locally, Someone Edits the Same Page on Web

**Situation**: You've been working on `Registry-Installation.md` locally for 30 minutes. Your colleague makes a quick fix to the same file on GitHub web and commits directly to master.

**What happens:**

- Your local `master-upload` branch is now out of sync with `master`
- When you try to merge to master later, there will be a conflict

**Resolution Steps:**

1. **First, commit your local work:**

   ```bash
   git add Registry-Installation.md
   git commit -m "Add UserSpice troubleshooting section to Registry-Installation"
   ```

2. **Pull the changes your colleague made:**

   ```bash
   git pull origin master
   ```

3. **Merge master into master-upload:**

   ```bash
   git merge master

   # Git will report a conflict:
   # CONFLICT (content): Merge conflict in Registry-Installation.md
   ```

4. **Resolve the conflict:**
   - Open `Registry-Installation.md`
   - Find the conflict markers (<<<<<<, =======, >>>>>>>)
   - Decide: Keep both changes (your section + their fix)
   - Remove the markers
   - Save the file

5. **Complete the merge:**

   ```bash
   git add Registry-Installation.md
   git commit -m "Merge master changes into master-upload (resolve conflict in Registry-Installation.md)"
   ```

6. **Continue working or merge to master:**

   ```bash
   # Option A: Continue working locally
   git pull origin master-upload

   # Option B: Merge to master to publish
   git checkout master
   git pull origin master
   git merge master-upload
   git push origin master
   ```

**Key Lesson**: Always pull before you push. Regular syncing prevents large conflicts.

### Scenario B: You Push to master-upload, Then Pull from master

**Situation**: You've completed work on a new page, pushed to master-upload, got approval, and now want to merge to master.

**Steps:**

1. **Verify your work is on master-upload:**

   ```bash
   git checkout master-upload
   git log --oneline -3
   # Should show your recent commits
   ```

2. **Switch to master and pull:**

   ```bash
   git checkout master
   git pull origin master
   ```

3. **Merge your changes:**

   ```bash
   git merge master-upload

   # Git will auto-merge if there are no conflicts
   # If there are conflicts, follow conflict resolution steps
   ```

4. **Push to publish:**

   ```bash
   git push origin master
   ```

5. **Update master-upload to match master:**

   ```bash
   git checkout master-upload
   git merge master
   ```

**Verify publication:**

- Go to GitHub wiki
- Refresh the page
- Your changes should appear

### Scenario C: Merge Conflict During Development

**Situation**: While you were editing locally, master received 3 new commits from web edits. When you try to push master-upload, there's a conflict.

**Steps:**

1. **First attempt to push:**

   ```bash
   git push origin master-upload
   # Error: failed to push some refs to 'origin'
   # Current branch master-upload is behind 'origin/master'
   ```

2. **Pull the latest:**

   ```bash
   git pull origin master-upload
   # Fetches your branch

   git pull origin master
   # Fetches master updates
   ```

3. **Merge master into master-upload:**

   ```bash
   git merge master

   # If conflict:
   # CONFLICT (content): Merge conflict in <file>
   ```

4. **Resolve conflicts:**
   - Open affected files
   - Fix conflict markers
   - Choose which version to keep or combine both
   - Save

5. **Complete and push:**

   ```bash
   git add <resolved-files>
   git commit -m "Merge master into master-upload, resolve conflicts"
   git push origin master-upload
   ```

**Recovery tip**: If the merge gets messy, you can abort and restart:

```bash
git merge --abort
# Then start over from step 3
```

### Scenario D: Major Refactoring Locally While Someone Edits Web

**Situation**: You're doing a comprehensive restructuring of 5 pages. Meanwhile, your colleague makes a quick typo fix to one of those pages on the web.

**Why this is risky**: Large structural changes + web edits = potential conflict disaster.

**Prevention (before you start):**

```bash
# 1. Announce you're doing major refactoring
# 2. Ask team to avoid web edits for a few hours
# 3. Coordinate timing

# 4. Then proceed with refactoring
git checkout master-upload
git pull origin master
```

**During your refactoring:**

```bash
# Work on your 5 pages
# Commit frequently (not one giant commit)
git add Architecture.md Understanding-the-Page-Framework.md
git commit -m "Restructure Architecture and Framework pages for clarity"

git add Development-Patterns.md
git commit -m "Reorganize Development-Patterns with new examples"

git add Home.md _Sidebar.md
git commit -m "Update navigation to reflect new structure"
```

**After refactoring, before merging:**

```bash
# 1. Pull master to see what web edits happened
git pull origin master

# 2. Merge master into your branch to integrate their changes
git merge master

# 3. Likely conflicts - resolve them
# 4. Test that your refactoring still works with their changes
# 5. Then merge to master and publish
```

**Lesson**: For major work, coordinate with teammates. Quick web edits are fine alone, but large refactoring needs communication.

---

## Best Practices

Follow these practices to minimize conflicts and keep the wiki healthy.

### Commit Frequency and Quality

### ✅ DO: Commit frequently with clear messages

```bash
# Instead of one giant commit:
# ❌ git commit -m "Updates to multiple pages"

# Do this:
git add Architecture.md
git commit -m "Expand Architecture page with database schema section"

git add Registry-Installation.md
git commit -m "Add PostgreSQL setup instructions to Registry-Installation"

git add _Sidebar.md
git commit -m "Update sidebar navigation to include new sections"
```

**Benefits:**

- Easy to revert specific changes if needed
- Clear history of what changed when
- Easier to find bugs using `git bisect`
- Good for code review

**Commit message standards:**

```text
[Type] Brief description (under 50 characters)

Optional longer explanation if context is helpful.
- Can be multiple lines
- Mention why, not just what

Type: Add, Update, Fix, Clarify, Refactor, Revert
```

### When to Merge master-upload to master

**Merge to master when:**

- ✅ Your changes are complete and tested
- ✅ You've reviewed the diffs one final time
- ✅ Navigation and cross-references are correct
- ✅ The change is ready for users to see
- ✅ Someone else has reviewed (if team policy requires)

**Hold off merging when:**

- ❌ You're still actively editing the page
- ❌ You're waiting for feedback
- ❌ The page isn't fully tested
- ❌ You're not sure about the content yet

**Merge command:**

```bash
git checkout master
git pull origin master
git merge master-upload
git push origin master
```

### Reviewing Changes Before Merging

Before publishing changes to master, review them thoroughly:

```bash
# See all changes on master-upload that aren't on master
git diff master...master-upload

# See changes file by file
git diff master...master-upload -- Architecture.md

# See full commit history
git log master..master-upload --oneline
```

**Review checklist:**

- [ ] All content is technically accurate
- [ ] Grammar and spelling are correct
- [ ] Markdown formatting is consistent
- [ ] Cross-references use correct page names
- [ ] `Last Updated` dates are current
- [ ] Code examples are valid and up-to-date
- [ ] No sensitive information is exposed

### Preventing Conflicts Through Communication

**Coordinate before major work:**

```text
Team channel/email:
"I'm starting a major refactor of Architecture.md
to clarify the data flow section.
Please avoid editing that page for the next 2 hours.
I'll ping when I'm ready for review."
```

**Avoid competing edits:**

- Assign specific pages to specific people when possible
- Quick fixes okay (typos, formatting)
- Large rewrites need coordination
- Master-upload is the staging area for review before publishing

### File Locking for Major Changes

For substantial refactoring, use informal "locks":

```bash
# Announce what you're working on
# Before starting, push a "WIP" (Work In Progress) commit
git add Architecture.md
git commit -m "WIP: Restructuring Architecture page (do not edit)"
git push origin master-upload

# Make your changes
# ...

# When done, replace WIP message
git add Architecture.md
git commit -m "Complete Architecture page restructure"
git push origin master-upload
```

Team members see the WIP in commit history and know to avoid that file.

---

## Troubleshooting

### "I forgot to pull before editing"

**Problem**: You edited files, but there are new changes on GitHub you don't have.

**Solution:**

```bash
# 1. Commit your changes first
git add your-file.md
git commit -m "Your work"

# 2. Pull the latest
git pull origin master-upload

# 3. Resolve any conflicts that occur
# (see Handling Merge Conflicts section)

# 4. Push your work
git push origin master-upload
```

### "I have a merge conflict, what do I do?"

**Problem**: Git won't merge due to conflicting changes.

**Solution**: Follow the "Handling Merge Conflicts" section (step-by-step guide provided there).

**Quick version:**

```bash
# 1. Open the conflicting file
code <filename>

# 2. Find <<<<<<< ======= >>>>>>> markers
# 3. Choose which version to keep or combine both
# 4. Remove the marker lines
# 5. Save the file

# 6. Complete the merge
git add <filename>
git commit -m "Resolve merge conflict"
git push origin master-upload
```

### "Changes I made aren't showing on the wiki"

**Problem**: You pushed commits to master-upload, but they don't appear on the GitHub wiki.

**Diagnosis**: GitHub wiki displays the `master` branch, not `master-upload`.

**Solution:**

1. **Verify you're on master-upload:**

   ```bash
   git branch
   # Should show * master-upload
   ```

2. **Verify your commits are there:**

   ```bash
   git log --oneline -5
   # Should show your recent commits
   ```

3. **Switch to master and merge:**

   ```bash
   git checkout master
   git pull origin master
   git merge master-upload
   git push origin master
   ```

4. **Verify on GitHub:**
   - Go to the wiki page
   - Refresh (Cmd+Shift+R or Ctrl+Shift+R)
   - Your changes should appear

### "I accidentally edited master instead of master-upload"

**Problem**: You made commits directly to the master branch locally.

### Situation 1: Not pushed yet

```bash
# 1. Check what you committed
git log master --oneline -3

# 2. Move those commits to master-upload
git checkout master-upload
git merge master

# 3. Revert master to match origin/master
git checkout master
git reset --hard origin/master

# 4. Now master-upload has your changes, master is clean
```

### Situation 2: Already pushed to origin/master

This is more serious because you've published to the wiki. Contact your team and:

```bash
# 1. Pull the remote state
git fetch origin

# 2. Check what was published
git log origin/master --oneline -5

# 3. Consider if you need to revert the publish
# Option A: If it's not a problem, just leave it
# Option B: If it needs to be undone:
git revert HEAD  # Creates a new commit that undoes the changes
git push origin master
```

### "The branches are out of sync"

**Problem**: Master and master-upload have diverged significantly and you're not sure of the state.

**Diagnosis:**

```bash
# See what each branch has
git log master --oneline -5
git log master-upload --oneline -5

# See what's different
git diff master...master-upload

# See commits unique to each branch
git log master..master-upload --oneline
git log master-upload..master --oneline
```

**Recovery:**

```bash
# 1. Make sure you're on master-upload
git checkout master-upload

# 2. Pull the latest from both branches
git pull origin master-upload
git pull origin master

# 3. Merge master into master-upload
git merge master

# 4. If conflicts, resolve them
# 5. Push the result
git push origin master-upload

# 6. Now they're in sync
```

### "I want to undo my last commit"

### Situation 1: Not pushed yet (safest)

```bash
# See your recent commits
git log --oneline -3

# Undo the last commit but keep the changes
git reset --soft HEAD~1

# The changes are back in "staging" ready to re-commit
git status

# Or undo the commit AND the changes
git reset --hard HEAD~1
# WARNING: This deletes the changes permanently
```

### Situation 2: Already pushed

```bash
# Don't use reset on pushed commits
# Instead, use revert (creates a new commit that undoes it)
git revert HEAD
git push origin master-upload
```

### "I want to see what changed between branches"

```bash
# See commits in master-upload not in master
git log master..master-upload --oneline

# See commits in master not in master-upload
git log master-upload..master --oneline

# See the actual content differences
git diff master...master-upload

# See differences in one file
git diff master...master-upload -- Registry-Installation.md
```

---

## Git Commands Reference

Quick reference for all git commands used in this workflow.

### Checking Status

```bash
# See current branch and file changes
git status

# See branch list
git branch

# See all branches including remote
git branch -a

# See recent commits
git log --oneline -10
```

### Branching

```bash
# Switch to a branch
git checkout master-upload

# Create a new branch (rare for this workflow)
git checkout -b feature-name

# Delete a local branch
git branch -D branch-name

# Track a remote branch
git branch --track master origin/master
```

### Getting Updates

```bash
# Fetch without merging (safe)
git fetch origin

# Fetch and merge in one step
git pull origin master-upload

# Pull from specific branch
git pull origin master
```

### Making Changes

```bash
# See all changes
git diff

# See changes to one file
git diff Registry-Installation.md

# Stage files
git add Registry-Installation.md Architecture.md

# Stage all changes (careful!)
git add .

# Unstage a file
git reset Registry-Installation.md

# See staged changes
git diff --cached
```

### Committing

```bash
# Commit staged changes
git commit -m "Your message"

# Commit with longer message
git commit -m "Title" -m "Longer explanation"

# Stage and commit all tracked files
git commit -am "Your message"
```

### Merging

```bash
# Merge a branch into current branch
git merge master

# Merge without auto-commit (for review)
git merge --no-edit master

# Abort a merge if it goes wrong
git merge --abort

# See commits being merged
git log HEAD..branch-to-merge --oneline
```

### Pushing

```bash
# Push to remote
git push origin master-upload

# Push with upstream tracking (first time)
git push -u origin master-upload

# Push to different remote branch
git push origin local-branch:remote-branch
```

### Undoing

```bash
# Undo uncommitted changes to a file
git checkout -- Registry-Installation.md

# Undo all uncommitted changes
git reset --hard

# Undo the last commit (keep changes)
git reset --soft HEAD~1

# Undo the last commit (delete changes)
git reset --hard HEAD~1

# Create a commit that undoes a previous commit
git revert commit-hash
```

### Inspecting

```bash
# Show what changed in a commit
git show commit-hash

# Show differences between branches
git diff branch1..branch2

# Show commits between branches
git log branch1..branch2 --oneline

# Find which commit introduced a change
git log -p -- filename
```

---

## Visual Diagrams

### Branch Relationship Diagram

```text
GitHub Remote Repository (origin)
│
├─ origin/master          ← Published (GitHub wiki displays this)
│  └─ Updated when: merged from master-upload
│     Viewers: All users
│
└─ origin/master-upload   ← Development staging area
   └─ Updated when: local work pushed
      Viewers: Development team

Local Repository
│
├─ master                 ← Mirrors origin/master
│  └─ Branch rule: Don't commit here locally
│     Merge from: master-upload
│
└─ master-upload          ← Main working branch
   └─ Branch rule: All development happens here
      Merge to: master (when ready to publish)
```

### Workflow Flow Diagram

```text
START: Want to edit the wiki?
│
├─ QUICK FIX (typo, one line)?
│  │
│  └─ GitHub Web Edit
│     ├─ Edit file on GitHub.com
│     ├─ Commit to master branch
│     ├─ Pull to local: git pull origin master
│     └─ Merge to master-upload: git merge master
│
└─ SUBSTANTIAL CHANGE (new section, restructure)?
   │
   ├─ Check branch: git branch
   │  └─ If not on master-upload: git checkout master-upload
   │
   ├─ Pull latest: git pull origin master-upload
   │
   ├─ Edit files locally
   │
   ├─ Review changes: git diff
   │
   ├─ Commit: git add <files> && git commit -m "message"
   │
   ├─ Push to staging: git push origin master-upload
   │
   ├─ Request review (if team policy)
   │
   ├─ Merge to master:
   │  ├─ git checkout master
   │  ├─ git pull origin master
   │  ├─ git merge master-upload
   │  └─ git push origin master
   │
   └─ DONE: Changes appear on wiki

RESOLUTION: If merge conflict during any merge:
    ├─ Open conflicting file
    ├─ Find <<<<<<< ======= >>>>>>> markers
    ├─ Choose/combine versions
    ├─ Save file
    ├─ git add <file>
    ├─ git commit -m "Resolve conflict"
    └─ Continue with merge
```

### Conflict Resolution Flowchart

```text
START: Got a merge conflict?
│
├─ UNDERSTAND THE CONFLICT
│  ├─ git status                    (see which files conflict)
│  ├─ code <filename>               (open the file)
│  └─ Find <<<<<<< ======= >>>>>>>  (locate the markers)
│
├─ ANALYZE THE VERSIONS
│  ├─ Your version (between <<<<<<< and =======)
│  └─ Their version (between ======= and >>>>>>>)
│
├─ DECIDE WHICH TO KEEP
│  │
│  ├─ Keep ONLY your version?
│  │  └─ Delete everything from <<<<<<< to >>>>>>>
│  │     then keep your content
│  │
│  ├─ Keep ONLY their version?
│  │  └─ Delete everything from <<<<<<< to >>>>>>>
│  │     then keep their content
│  │
│  └─ Keep BOTH versions?
│     └─ Keep both sections, remove all markers
│        (might need to reorganize)
│
├─ CLEAN UP MARKERS
│  ├─ Delete <<<<<<< HEAD line
│  ├─ Delete ======= line
│  ├─ Delete >>>>>>> branch-name line
│  └─ Save file
│
├─ COMPLETE THE MERGE
│  ├─ git add <filename>
│  ├─ git commit -m "Resolve conflict in <filename>"
│  └─ Continue with merge/push
│
└─ DONE: Conflict resolved
```

### Sync Timing Diagram

```text
Timeline of events (not to scale)

10:00 AM
├─ You: Pull from master-upload    → Local is up-to-date
├─ You: Start editing Architecture.md
│
10:15 AM
├─ Team member: Web edit to Registry-Installation.md → Pushed to origin/master
│
10:30 AM
├─ You: Commit your changes       → Local only
├─ You: Push to master-upload      → origin/master-upload updated
│
10:45 AM
├─ You: Want to merge to master
├─ You: Pull origin/master         → You get team member's changes
├─ You: Merge master into master-upload → No conflict (different files)
├─ You: Merge master-upload to master  → Publishes both sets of changes
│
11:00 AM
├─ Wiki shows both sets of changes  → Users see the updates
```

---

## Quick Reference Card

Print or bookmark this quick reference for common tasks.

### Before You Start Work

```bash
git branch                           # Verify on master-upload
git pull origin master-upload        # Get latest work
git pull origin master               # Get published changes
git merge master --no-edit           # Sync branches
```

### Making a Change

```bash
# Edit files in your editor
# Then:

git status                           # See what changed
git diff Registry-Installation.md          # Review specific file
git add Registry-Installation.md           # Stage the file
git commit -m "Your message"         # Commit locally
git push origin master-upload        # Push to staging
```

### Merging to Publish

```bash
git checkout master                  # Switch to master
git pull origin master               # Get latest
git merge master-upload              # Merge your work
git push origin master               # Publish to wiki
git checkout master-upload           # Back to work branch
git merge master                     # Keep in sync
```

### If Conflict Occurs

```bash
code <conflicting-file>              # Open editor
# Find and fix <<<<<<< ======= >>>>>
git add <conflicting-file>           # Stage resolution
git commit -m "Resolve conflict"     # Complete merge
git push origin master-upload        # Continue
```

---

## Document History

| Date | Author | Change |
| ------ | -------- | -------- |
| 2026-02-02 | Documentation Team | Initial creation of comprehensive workflow guide |

## Related Documentation

- [Home.md](Home) - Wiki overview
- [_Sidebar.md](_Sidebar) - Navigation structure
- GitHub Repository: <https://github.com/unibrain1/elanregistry>
- GitHub Wiki: <https://github.com/unibrain1/elanregistry/wiki>

## Need Help?

- **Git basics**: `git help <command>` (e.g., `git help merge`)
- **Specific errors**: Check the Troubleshooting section
- **Workflow questions**: Review the relevant scenario in Common Scenarios
- **Team coordination**: Contact your team lead
