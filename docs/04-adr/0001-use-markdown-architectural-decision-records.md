---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The site rests on a few choices (one static file, GitHub Pages through GitHub Actions, a separate showcase repository) that are visible only in the code and the README. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Records must live in the repository, next to the code they describe.
* Records must be plain text that reads well in a diff.
* Each record should show the options and trade-offs, not only the result.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture include a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The date is the commit that first added the records (`83868a1`, 2026-12-05).

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`, `.github/workflows/deploy.yml`, `docs/04-adr/`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Decisions 0002 to 0005 are listed in the [ADR index](README.md). MADR: https://adr.github.io/madr/
