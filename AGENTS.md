# PROJECT_NAME -- design conventions

Read this before changing anything structural. Replace this paragraph with what
a newcomer to *this* project has to know first: what it is for, and the one
mistake it exists to make impossible.

Read the [organisation-wide agent conventions](https://github.com/shinobi-dosho/.github/blob/main/AGENTS.md)
before starting work. It covers worktree isolation, cross-repository references,
context management, verification and attribution. Explicit repository-specific
rules here take precedence.

## Core rule

Describe any project-specific design rule here, including deliberate exclusions.

## Scope

State what this project does **not** do, and where that work belongs instead.
This section is load-bearing: it is what lets a reviewer reject a useful feature
without arguing about whether it is useful.

## Architecture

Replace with the shape of the code: the entry points, the module that owns each
concern, and the invariants that are easy to break by accident.

## Tests describe behaviour, not construction

Describe the project-specific test fixtures and behavioural contracts here.
Follow the organisation baseline for regression tests.

## Documentation verification

Use absolute GitHub links to repository-root files in `CONTRIBUTING.md`,
which is rendered by Sphinx. Check the warning-as-error docs build when
changing those references.
