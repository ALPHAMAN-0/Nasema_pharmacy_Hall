---
status: accepted
date: 2026-06-05
decision-makers: project maintainers
---

# Static single-file site without a build step

## Context and Problem Statement

The showcase must be cheap to host and easy to edit. The README calls it a ready-to-deploy site with no build step. The site is one page with inline CSS and JavaScript, and the only script is a menu toggle. Should the site use a framework, a bundler or a site generator?

## Decision Drivers

* One maintainer must be able to edit and publish the page quickly.
* No build tool or lock file to maintain.
* Free static hosting.

## Considered Options

* One static file (`index.html`) with inline CSS and JavaScript, no build step
* Single-page app with a bundler
* Static site generator

## Decision Outcome

Chosen option: "One static file with inline CSS and JavaScript, no build step", because the page is small and static, and editing and opening one file is enough to publish a change.

### Consequences

* Good, because opening `index.html` in a browser shows the site.
* Good, because editing one file publishes a change.
* Bad, because styles and script sit in one long file (about 600 lines).
* Bad, because the file can grow hard to maintain if more pages are added.

### Confirmation

The repository has no package manifest and no build files. `index.html` at the repository root is the only page, and `.github/workflows/deploy.yml` uploads the root as it is, with no build job.

## Pros and Cons of the Options

### Single-page app with a bundler

* Good, because components and shared styles are easier to grow.
* Bad, because it needs a build step, a manifest and a lock file.

### Static site generator

* Good, because templates and content files separate the content from the markup.
* Bad, because it adds a generator and its configuration (inferred).
* Bad, because it is not needed for one page (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html`, `README.md`, `.github/workflows/deploy.yml`. The first commit that added `index.html` is `6a83872` (2026-06-05). The original reasoning was not recorded; points marked (inferred) are reconstructed.
