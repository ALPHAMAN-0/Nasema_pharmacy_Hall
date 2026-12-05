---
status: accepted
date: 2026-06-05
decision-makers: project maintainers
---

# Publish with GitHub Pages through GitHub Actions

## Context and Problem Statement

The site needs free public hosting, and it should update when `main` changes. How should the repository root be published?

## Decision Drivers

* Free hosting with no paid service.
* A push to `main` should publish the site without a manual upload.
* No deploy secrets to manage.

## Considered Options

* GitHub Pages, deployed by a GitHub Actions workflow that uploads the repository root
* Pages served directly from a branch
* Another static host

## Decision Outcome

Chosen option: "GitHub Pages, deployed by a GitHub Actions workflow that uploads the repository root", because the workflow publishes the root on every push to `main` and on manual run, and it enables Pages itself so the first run does not fail.

### Consequences

* Good, because each push to `main` publishes the site.
* Good, because no deploy secrets are needed; the workflow uses only GitHub-provided permissions.
* Bad, because Pages must be set to the GitHub Actions source. The README says to do this by hand if the first run fails.

### Confirmation

`.github/workflows/deploy.yml` uses `actions/configure-pages`, `actions/upload-pages-artifact` and `actions/deploy-pages`, with `path: '.'`. Whether Pages is enabled on the repository cannot be read from the files.

## Pros and Cons of the Options

### Pages served from a branch

* Good, because no workflow file is needed.
* Bad, because there is less control over what is published.
* Neutral, because the workflow was written to publish the root and enable Pages itself (inferred).

### Another static host

* Good, because it offers preview builds and custom domains.
* Bad, because it needs another account to manage (inferred).
* Neutral, because GitHub Pages is free and already in use (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.github/workflows/deploy.yml`, `README.md`. The workflow first appears in commit `6a83872` (2026-06-05). Anyone with push access to `main` can change the live site. The original reasoning was not recorded; points marked (inferred) are reconstructed.
