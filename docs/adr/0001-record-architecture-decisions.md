# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date above is when this record was made. The repo had no earlier ADRs.

## Context
The repo has several decisions that shape the site: a single static file, GitHub Pages hosting, and a separate app repo. These are visible only in the code and README. Without a record, a later change could break them without anyone noticing. Nothing in the repo shows how decisions were recorded before this.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, in the Nygard format from adr.github.io.

## Alternatives Considered
### Alternative 1: Keep decisions in the README only
- **Pros**: One file to read.
- **Cons**: The README is about deployment. Decisions and their reasons would be mixed in with usage notes.
- **Why not**: (inferred) The README does not hold decision records, and it would grow hard to scan.

### Alternative 2: Wiki or issue tracker
- **Pros**: Easy to edit.
- **Cons**: Not in the repo. Changes do not go through pull requests.
- **Why not**: (inferred) The repo has no wiki or issue records for decisions.

## Consequences
### Positive
- Decisions are reviewed with the code that they change.
- New readers can see why the site is built this way.

### Negative
- Each decision needs a short file.

### Risks
- ADRs can go out of date if no one adds one for a new decision.
