# ADR-0002: Static single-file site without a build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The showcase must be cheap to host and easy to edit. The README says it is a "ready-to-deploy" site with "no build step". The site has one page with inline CSS and JavaScript. The JavaScript is a single menu toggle.

## Decision
We keep the site as one static file, `index.html`, with inline CSS and JavaScript. We use no framework and no build tool.

## Alternatives Considered
### Alternative 1: Single-page app with a bundler
- **Pros**: Components and shared styles. Easier to grow.
- **Cons**: Needs a build step, a manifest and a lock file.
- **Why not**: (inferred) The page is small and static. The README stresses no build step.

### Alternative 2: Static site generator
- **Pros**: Templates and content files.
- **Cons**: Adds a generator and its configuration.
- **Why not**: (inferred) Not needed for one page.

## Consequences
### Positive
- Opening `index.html` in a browser shows the site.
- Editing one file publishes a change.

### Negative
- Styles and script sit in one long file (about 600 lines).

### Risks
- The file can grow hard to maintain if more pages are added.
