---
status: accepted
date: 2026-06-05
decision-makers: project maintainers
---

# Keep the showcase separate from the app source

## Context and Problem Statement

The app is a desktop program, and its code lives in another repository named in the README. This folder is a portfolio page, not part of the app build. Should the page live in the app repository or in its own repository?

## Decision Drivers

* The page can be public while the app stays private.
* The page should have no build dependency on the app.

## Considered Options

* A separate showcase repository that holds only the static page and its deploy workflow
* The page inside the app repository

## Decision Outcome

Chosen option: "A separate showcase repository that holds only the static page and its deploy workflow", because the page is a portfolio piece with its own visibility, and the app's source stays in its own repository.

### Consequences

* Good, because the page can be public while the app stays private.
* Good, because the page has no build dependency on the app.
* Bad, because changes to the app's features shown on the page need a manual update here.

### Confirmation

The repository holds only the static page (`index.html`), its deploy workflow and its notes. It contains no app source files.

## Pros and Cons of the Options

### Page inside the app repository

* Good, because there is one repository to manage.
* Bad, because the page and the app would share history, settings and visibility.
* Neutral, because the README says to copy this folder into a separate repository (inferred as the reason).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`, `index.html`. The README first appears in commit `6a83872` (2026-06-05). The README and this repository disagree on whether the app repository is public; see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md). The original reasoning was not recorded; points marked (inferred) are reconstructed.
