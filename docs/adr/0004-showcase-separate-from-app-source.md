# ADR-0004: Keep the showcase separate from the app source

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is a desktop program. Its code lives in another repository, named in the README. The README calls this folder a "deploy bundle" for a separate site repo. The site is a portfolio page, not part of the app build.

## Decision
We keep the showcase in its own repo. It holds only the static page and its deploy workflow. The app's source stays in its own repository.

## Alternatives Considered
### Alternative 1: Put the page inside the app repo
- **Pros**: One repo to manage.
- **Cons**: The page and the app would share history, settings and visibility.
- **Why not**: (inferred) The README says to copy this folder into a separate repo.

## Consequences
### Positive
- The page can be public while the app stays private.
- The page has no build dependency on the app.

### Negative
- Changes to the app's features on the page need a manual update here.

### Risks
- The README and this repo disagree on whether the app repo is public. See [section 11](../architecture/11-risks-and-technical-debt.md).
