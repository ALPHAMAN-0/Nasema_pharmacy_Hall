# 7. Deployment view

## Build

Not applicable: there is no build step, no package manifest and no lock file. The site is served as the files are.

## Run locally

Open `index.html` in a browser (`README.md`). The location map only loads when the page is served online.

## Hosting

- The repo root is served by GitHub Pages from `main`. The workflow publishes the repo root on each push to `main` (`.github/workflows/deploy.yml`).
- The single job `deploy` runs these steps in order: `actions/checkout`, `actions/configure-pages` with `enablement: true`, `actions/upload-pages-artifact` with path `.`, and `actions/deploy-pages`.
- Permissions are `contents: read`, `pages: write` and `id-token: write`. A concurrency group named `pages` queues deploys without cancelling them.
- Pages must be set to the GitHub Actions source. `README.md` gives this as a manual step if the first run fails.
- Whether Pages is enabled on this repo is not verified from the files (inferred).

## Environment variables

Not applicable: the page and the workflow read no environment variables or secrets.
