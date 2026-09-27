# CLAUDE.md — Elan Registry Wiki

Guidance for Claude Code working in this repository.

This is the **GitHub wiki** for [elan-registry/registry][repo]. It is a separate
git repository from the application code. The application's own `CLAUDE.md` is
the authority on how to write code. This file governs what belongs on this wiki
and how to publish it.

## What belongs here — and what does not

The estate has two documentation surfaces, and the dividing line is not "concept
vs. detail" (almost every topic has both). It is falsifiability:

> **If a code change can falsify it, it lives in the repo**, updated in the same
> pull request as the change. **The wiki holds only what someone reads before
> they have the repo open** — onboarding narrative, domain concepts, and
> installation from zero. Exactly one document owns each topic. Everything else
> links to it.

**Belongs on the wiki:**

- What UserSpice is and why the project uses it
- Domain concepts — the Users vs. Owners distinction, what the registry is for
- Installation from nothing, for someone who has not cloned anything yet
- Narrative onboarding that reads start-to-finish

**Belongs in the repo, not here:**

- Schemas, column names, table lists
- Class names, method signatures, file paths
- Commands, config keys, tool versions
- Anything you would have to check against code to be sure of

**A practical test before adding a code block to a wiki page:** would this need
editing if someone renamed a method next week? If yes, it belongs in
`docs/development/`, and the wiki should link to it instead.

> **Do not present wiki code samples as patterns to copy.** Several pages
> currently contain example code that may differ from the codebase. Examples
> can contain invalid method calls, outdated signatures, or stale directory
> paths.
> When writing code, read the source or the repo docs. Treat any code on this
> wiki as illustrative-and-possibly-stale until verified.

## Publishing — the two-branch workflow

This repository genuinely uses two branches. It is not optional and not
vestigial:

| Branch | Role |
| --- | --- |
| `master` | **Published.** This is what readers see on github.com. `origin/HEAD` points here. |
| `master-upload` | **Working branch.** Make all edits here. |
| `main` | **Dead.** 119 commits behind `master`, left over from the wiki's creation. Ignore it. Do not push to it. |

**Use the `/publish-wiki` command** (`.claude/commands/publish-wiki.md`) rather
than driving git by hand. It commits on `master-upload`, pushes, fast-forwards
`master`, pushes, and verifies — in that order, with the checks that matter.

If you do run the steps manually, the constraints are:

- Never edit `master` directly, and never force-push it.
- The publish step is `git merge master-upload --ff-only`. If that fails,
  **stop** — a non-fast-forward means `master` has diverged and needs a human.
- Stage content files explicitly. Do not `git add -A`.
- Verify after pushing: `git log origin/master -1` should show your commit.

## Linking to the application repo

Relative paths do not resolve across repositories. Always use absolute URLs, and
always on the `main` branch — **the application repo's default branch is `main`,
even though this wiki's is `master`.** Getting these confused produces links that
404 silently.

```markdown
[USERSPICE_FUNCTIONS.md](https://github.com/elan-registry/registry/blob/main/docs/development/USERSPICE_FUNCTIONS.md)
```

- Docs: `https://github.com/elan-registry/registry/blob/main/docs/development/<FILE>.md`
- Source: `https://github.com/elan-registry/registry/blob/main/<path>`
- Directories: `https://github.com/elan-registry/registry/tree/main/<path>`

The owner/repo pair is `elan-registry/registry`. Not `unibrain1/elanregistry`,
not `jimboone/elan-registry` — both appear in old links and both are wrong.

**Before adding a link to a repo file, confirm the file exists.** Dead
cross-repo links are the most common defect on this wiki, because nothing
validates them: the repo has a documentation checker in CI, but a GitHub wiki
cannot run Actions, so this surface is unguarded. That makes care at authoring
time the only control.

## Page conventions

Each page ends with a metadata footer:

```markdown
---

**Last Updated**: YYYY-MM-DD
**Applies to Versions**: vX.Y.Z+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed | Needs Review

**Previous**: [Page](Page) | **Home**: [Home](Home) | **Next**: [Page](Page)
```

`Content-Review-Status` means the content has been checked against the code.
It does not mean someone proofread the prose. Set `Needs Review` when you change
substance without verifying it. Set `Reviewed` only after you verify it.

**The field is mandatory.** Its value comes from the field being present on
every page: a reader can then tell a verified page from an unverified one. A
page with no status is worse than one marked `Needs Review`, because it looks
identical to a checked page. If you add a page, add the footer.

Use H2 for sections and H3 for subsections. Use language-tagged code fences.
Update `_Sidebar.md` when you add or remove a page. Keep the terms clear:
**Users** is the authentication concept. **Owners** is the registry domain
concept.

## Repository layout

```text
Home.md                    Landing page and reading order
_Sidebar.md                Left navigation — update when adding pages
_Footer.md                 Footer navigation
<Topic>.md                 Content pages (30 at time of writing)
.claude/commands/          publish-wiki.md
```

There is no `WIKI-WORKFLOW.md`. The publish procedure is in
`.claude/commands/publish-wiki.md` and is summarised above.

## Audience

Two readers, weighted equally:

- **Experienced developers** new to this codebase and to UserSpice. They skim
  and search. Do not over-explain general PHP or git.
- **AI coding assistants**, which read this to decide what to write. Ambiguity
  and staleness here become defects in generated code.

Write declaratively. State what is true, name what is broken, and mark
uncertainty explicitly rather than hedging — an explicit "unverified" is more
useful to both readers than confident prose that turns out to be wrong.

### Use the `asd-ste100` skill

Load the `asd-ste100` skill (Simplified Technical English) before you write or
update any page on this wiki, including this file. Apply it to new text and to
text you change. Do not rewrite untouched sections as a side effect.

- **Content pages** (narrative, concepts, onboarding): use **STE-flavored**
  mode.
- **Step-by-step procedures, installation steps, and this `CLAUDE.md`**: use
  **Strict** mode.

The skill does not apply to code blocks, file paths, identifiers, or quoted
error text. Keep those exact.

---

**Last Updated**: 2026-09-25
**Applies to**: Elan Registry v2.29.0+, UserSpice 6.x.x

[repo]: https://github.com/elan-registry/registry
