# Development Workflow Guide

Use a short, repeatable workflow for each change:

1. Read the current Registry documentation.
2. Make one focused change.
3. Run the checks for that change.
4. Review the result.
5. Commit the code and its documentation together.

The Registry repository owns its branch rules, commands, release steps, and
deployment process. Those details can change. Read its
[DEPLOYMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)
and [TESTING_STRATEGY.md](https://github.com/elan-registry/registry/blob/main/docs/development/TESTING_STRATEGY.md)
for current instructions.

For a new developer, start with the Wiki's
[development installation guide](Registry-Installation-Development). It
describes how to prepare a local environment.

## How a change reaches main

This is the shape of the pipeline, not its exact commands or flags — those
change independently of this diagram. Read
[DEPLOYMENT.md](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md)
for the current hook and CI details.

```mermaid
flowchart TD
    subgraph Local["Local git hooks"]
        A[commit-msg] --> B[pre-commit<br/>standards, lint, unit tests, PHPStan]
        B --> C[pre-push<br/>integration suite against a real DB]
    end

    subgraph GitHub["GitHub Actions"]
        D[Tests<br/>unit + regression]
        E[Static Analysis<br/>PHPStan, standards, eslint, docs]
        F[CodeQL<br/>security scanning]
        G[Claude Code Review<br/>advisory, posts PR comments]
    end

    C -->|git push| D
    C -->|git push| E
    C -->|git push| F
    C -->|git push| G

    D --> H{All required checks green?}
    E --> H
    F --> H
    H -->|yes| I[Squash-merge into<br/>the milestone branch]
    H -->|no| J[Fix and push again]
    J --> D
```

Only `pre-push` touches a real database — no GitHub Actions workflow runs
the integration suite, so a local push is the only place that gate exists.
`git push --no-verify` skips every local hook; it exists for emergencies,
not routine use.

---

**Last Updated**: 2026-10-06
**Content-Review-Status**: Reviewed
