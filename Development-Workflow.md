# Development Workflow Guide

This guide covers the complete development workflow for Elan Registry: installation, git basics, the feature development cycle, and merge conflict resolution.

If you're already familiar with git and GitHub, see [Quick Reference](Quick-Reference) for a condensed version.

## Table of Contents

- [Command Types Used in This Guide](#command-types-used-in-this-guide)
- [1. Getting Started — Installation](#1-getting-started--installation)
- [2. Git Basics](#2-git-basics)
- [3. Feature Development Workflow](#3-feature-development-workflow)
- [4. Handling Merge Conflicts](#4-handling-merge-conflicts)
- [5. Useful Git Commands Reference](#5-useful-git-commands-reference)
- [6. Getting Help](#6-getting-help)

## Command Types Used in This Guide

| Command | Type | Where It Works |
| --- | --- | --- |
| `git ...` | Standard git command | Any terminal |
| `composer ...` | PHP package manager | Any terminal |
| `npm ...` | Node.js package manager | Any terminal |
| `/issue`, `/commit`, `/simplify`, etc. | Claude Code plugin command | Claude Code CLI for this repository |

---

## 1. Getting Started — Installation

### Prerequisites

- **1.0** PHP 8.2+ (`php -v`)
- **1.1** MySQL 8.0+ (`mysql --version`)
- **1.2** Composer — <https://getcomposer.org> (`composer --version`)
- **1.3** Node.js and npm — <https://nodejs.org> (`node --version && npm --version`)
- **1.4** Git (`git --version`)
- **1.5** GitHub CLI — <https://cli.github.com> (`gh --version`)

### Clone and Install

- **1.6** Clone the repository:

  ```bash
  git clone https://github.com/jimboone/elan-registry.git
  cd elan-registry
  ```

- **1.7** Install dependencies:

  ```bash
  composer install
  npm install
  ```

- **1.8** Setup git hooks (CRITICAL — runs quality checks before each commit):

  ```bash
  ./scripts/setup-git-hooks.sh
  ```

- **1.9** Verify hooks installed:

  ```bash
  ./scripts/check-hooks-status.sh
  ```

### Configuration and Testing

- **1.10** Configure your local environment. See the [environment configuration](https://github.com/jimboone/elan-registry/blob/main/docs/development/ENVIRONMENT.md) guide for database credentials and API keys. Never commit sensitive data — use `.env` (in `.gitignore`).

- **1.11** Verify setup with a quick test:

  ```bash
  composer test:quick
  ```

- **1.12** Read the [coding standards](https://github.com/jimboone/elan-registry/blob/main/docs/development/CODING_STANDARDS.md) and [Quick Reference](Quick-Reference) before coding.

---

## 2. Git Basics

### Key Concepts

- **2.0** **Repository:** Project folder with all files and complete change history. You cloned a remote copy from GitHub.
- **2.1** **Branch:** Independent line of development. Make changes in isolation, then merge back.
- **2.2** **Commit:** Snapshot of changes with a descriptive message.
- **2.3** **Push:** Upload local commits to GitHub.
- **2.4** **Pull Request (PR):** Formal request to merge changes. Requires review before merging.

### Golden Rules

- **2.5** Never commit directly to `main` — use feature branches.
- **2.6** Always create a Pull Request — code gets reviewed before merging.
- **2.7** Keep `main` up to date — pull latest before starting new work.
- **2.8** Use descriptive branch names: `fix/user-login-bug`, `feature/car-search-filters`.

---

## 3. Feature Development Workflow

Features typically span multiple issues with a shared feature/milestone branch. Steps are marked **[git]** for git commands, **[claude]** for Claude Code plugins, or **[you]** for manual actions.

**For each issue:**

```text
/issue → review code → /simplify → /commit → test → merge into feature branch → push → delete issue branch
```

**When all issues are complete:**

```text
merge main into feature branch → /commit-push-pr (PR to main) → /review-pr → repo owner merges
```

> **Standalone issues (no milestone/feature branch)** branch from `main` and create a PR directly to `main`. Use `/issue` and it will detect the correct base automatically.

### Authenticate GitHub CLI (one-time setup) [you]

- **3.0** Claude Code needs permission to access GitHub on your behalf (to read issues, create pull requests, etc.). You grant this by running the following command **in your terminal** (not in Claude Code):

  ```bash
  gh auth login
  ```

  This opens a browser where you log in to your GitHub account. Follow the prompts to complete authentication. You only need to do this **once per machine**. If you skip this step, commands like `/issue` and `/commit-push-pr` will fail.

### Pull the latest code and prepare [git]

- **3.1** Always start by pulling the latest code and cleaning up from previous work:

  ```bash
  git checkout main
  git pull origin main
  ```

- **3.2** Clean up old branches that have been merged and removed from GitHub [claude]:

  ```text
  /clean_gone
  ```

### Ensure the feature branch exists (if needed) [git]

- **3.3** If your issue has a milestone with a matching feature branch (e.g., `feature/v2.17.0`), that's your base. Check if it exists:

  ```bash
  git branch -a | grep feature/v2.17.0
  ```

- **3.4** If it doesn't exist, create it from `main`:

  ```bash
  git checkout -b feature/v2.17.0
  git push -u origin feature/v2.17.0
  ```

  > Note: `/issue` can create this for you automatically.

### Use `/issue` to start work [claude]

- **3.5** Run the `/issue` command with the issue number:

  ```text
  /issue 423
  ```

- **3.6** `/issue` automatically detects the correct base branch (feature branch or `main` based on the issue's milestone), creates an issue branch, explores the codebase, plans implementation, writes code, runs tests, and performs a security review. You stay in control — nothing is committed or pushed yet.

### Review the code [you]

- **3.7** **IMPORTANT:** Do not blindly trust AI-generated code. Review every change:

  ```bash
  git diff
  ```

  Check for logic errors, incorrect assumptions, missing edge cases, and code you don't understand.

- **3.8** Ask Claude Code to fix any issues before proceeding. You are responsible for the code that gets committed.

### Clean up the code (optional, recommended) [claude]

- **3.9** Improve clarity and maintainability:

  ```text
  /simplify
  ```

### Commit the changes [claude]

- **3.10** When satisfied:

  ```text
  /commit
  ```

  > **NOTE:** Pre-commit hooks run quality checks on staged files:
  > 1. PHP Coding Standards (security, type hints, docs)
  > 2. Markdown Linting
  > 3. Regression Test Validation
  > 4. Unit Tests (if critical files modified)
  > 5. PHPStan Static Analysis
  > 6. JavaScript Linting (if JS files modified)
  >
  > If any check fails, the commit is rejected. **You are responsible for fixing the problems** and re-committing.

### Test locally [you]

- **3.11** Run test suites:

  ```bash
  composer test:quick              # Unit tests (under 30s)
  composer test:medium             # Unit + Integration tests
  ```

- **3.12** If your changes affect the UI:

  ```bash
  npm run playwright:test
  ```

- **3.13** Do manual functional testing in your browser. Exercise the feature, check edge cases and error states.

- **3.14** **IMPORTANT:** Never merge untested code. You are responsible for code quality.

### Merge into the feature branch [git]

- **3.15** Once the code is reviewed, committed, and all tests pass, merge your issue branch into the feature branch locally:

  ```bash
  git checkout feature/v2.17.0
  git pull origin feature/v2.17.0
  git merge <your-issue-branch>
  ```

  Resolve any conflicts (see [section 4](#4-handling-merge-conflicts)).

- **3.16** Push the updated feature branch:

  ```bash
  git push origin feature/v2.17.0
  ```

- **3.17** Delete the issue branch locally:

  ```bash
  git branch -d <your-issue-branch>
  ```

- **3.18** Repeat steps 3.5–3.17 for each remaining issue in the milestone.

### When all issues are complete: create the milestone PR [git + claude]

- **3.19** Once all issues are merged into the feature branch, update it with the latest `main`:

  ```bash
  git checkout feature/v2.17.0
  git pull origin feature/v2.17.0
  git merge main
  ```

  Resolve any conflicts (see [section 4](#4-handling-merge-conflicts)).

- **3.20** Create a PR from the feature branch targeting `main` [claude]:

  ```text
  /commit-push-pr
  ```

  > This PR represents the complete milestone. Include `Closes #423, Closes #424, Closes #425` (all issue numbers) in the PR body so issues close automatically on merge.

- **3.21** Run a comprehensive review [claude]:

  ```text
  /review-pr
  ```

- **3.22** Fix any issues identified by the review. Commit your fixes, push the feature branch, and re-run `/review-pr` until all issues are resolved.

- **3.23** The repo owner reviews and merges this PR. Your work is done.

### Standalone issues (no milestone)

- **3.24** For issues not part of a milestone, `/issue` branches from `main`. After committing and testing, create a PR directly to `main`:

  ```text
  /commit-push-pr
  ```

- **3.25** Run `/review-pr`, fix any issues, then the repo owner reviews and merges.

---

## 4. Handling Merge Conflicts

### What is a Merge Conflict?

When two people edit the same lines in the same file, git can't automatically decide which changes to keep. This is normal in team development.

### Identifying a Conflict

Git tells you explicitly:

```text
CONFLICT (content): Merge conflict in path/to/file.php
```

The conflicted file contains markers:

```text
<<<<<<< HEAD
  your changes here
=======
  their changes here
>>>>>>> branch-name
```

- **4.0** Section between `<<<<<<<` and `=======` is YOUR code.
- **4.1** Section between `=======` and `>>>>>>>` is the INCOMING code.

### Resolving a Conflict

- **4.2** Open the conflicted file.
- **4.3** Look for conflict markers.
- **4.4** Decide which changes to keep: yours only, theirs only, or both combined.
- **4.5** Remove ALL conflict markers.
- **4.6** Save the file.
- **4.7** Stage the resolved file:

  ```bash
  git add path/to/file.php
  ```

- **4.8** Complete the merge:

  ```bash
  git commit
  ```

  Or if rebasing:

  ```bash
  git rebase --continue
  ```

### Example

**Before** (conflicted):

```php
<<<<<<< HEAD
function getUserName($id) {
    return "John Doe";
=======
function getUserName($id) {
    $user = getUser($id);
    return $user->name;
>>>>>>> feature/user-lookup
}
```

**After** (resolved):

```php
function getUserName($id) {
    $user = getUser($id);
    return $user->name;
}
```

### Update Your Branch Before Creating a PR

To avoid conflicts when merging, pull the latest `main` into your feature branch first:

- **4.9** Update your branch:

  ```bash
  git checkout main
  git pull origin main
  git checkout your-feature-branch
  git merge main
  ```

- **4.10** Resolve any conflicts using steps 4.2–4.8 above.

### Tips to Reduce Conflicts

- **4.11** Communicate with teammates about what you're working on.
- **4.12** Keep branches short-lived — finish and merge quickly.
- **4.13** Smaller, focused PRs that change fewer files reduce conflicts.

---

## 5. Useful Git Commands Reference

| Command | Description |
| --- | --- |
| `git status` | Check status and current branch |
| `git diff` | View line-by-line changes |
| `git diff --staged` | View staged changes |
| `git log --oneline -10` | View 10 most recent commits |
| `git branch` | List local branches |
| `git branch -a` | List all branches (local + remote) |
| `git checkout -b branch-name` | Create and switch to new branch |
| `git checkout branch-name` | Switch to existing branch |
| `git stash` | Temporarily save uncommitted changes |
| `git stash pop` | Restore saved changes |
| `git branch -d branch-name` | Delete a local branch |

---

## 6. Getting Help

- Read the [coding standards](https://github.com/jimboone/elan-registry/blob/main/docs/development/CODING_STANDARDS.md) for code quality requirements
- See [Quick Reference](Quick-Reference) for common tasks
- Check GitHub Issues for "good first issue" labels
- Start your first feature with `/issue <number>`

Welcome to the team!
