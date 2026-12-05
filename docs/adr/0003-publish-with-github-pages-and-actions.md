# ADR-0003: Publish with GitHub Pages through GitHub Actions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The site needs free public hosting. It should update when `main` changes. The workflow in `.github/workflows/deploy.yml` deploys on push to `main` and on manual run. The workflow also enables Pages on its own, so the first run does not fail.

## Decision
We publish the repo root to GitHub Pages with the official `actions/configure-pages`, `actions/upload-pages-artifact` and `actions/deploy-pages` actions.

## Alternatives Considered
### Alternative 1: Pages from a branch
- **Pros**: No workflow file needed.
- **Cons**: Less control over what is published.
- **Why not**: (inferred) The workflow was written to publish the repo root and to enable Pages itself.

### Alternative 2: Another static host
- **Pros**: Preview builds and custom domains.
- **Cons**: Another account to manage.
- **Why not**: (inferred) GitHub Pages is free and already used.

## Consequences
### Positive
- Each push to `main` publishes the site.
- No deploy secrets are needed.

### Negative
- Pages must be set to the GitHub Actions source. The README says to do this by hand if the first run fails.

### Risks
- Anyone with push access to `main` can change the live site.
