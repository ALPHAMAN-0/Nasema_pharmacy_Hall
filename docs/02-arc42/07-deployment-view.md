# 7. Deployment view

The site is deployed by one workflow to GitHub Pages. The diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no build step, no package manifest and no lock file. The site is served as the files are.

## Run locally

Open `index.html` in a browser (`README.md`). The location map loads only when the page is served online.

## Hosting

- The repository root is served by GitHub Pages from `main`. The workflow publishes the root on each push to `main` and on manual run (`workflow_dispatch`).
- The single job `deploy` runs on `ubuntu-latest` with these steps, in order: `actions/checkout@v4`, `actions/configure-pages@v5` with `enablement: true`, `actions/upload-pages-artifact@v3` with path `.`, and `actions/deploy-pages@v4`.
- Permissions are `contents: read`, `pages: write` and `id-token: write`. A concurrency group named `pages` queues deploys without cancelling them.
- Pages must be set to the GitHub Actions source. `README.md` gives this as a manual step if the first run fails.
- Whether Pages is enabled on this repository cannot be read from the files (inferred).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local | Open `index.html` as a file. The map does not load. |
| Production | The GitHub Pages URL for the repository, after the workflow runs. The URL depends on the repository name (`README.md`). |

There is no preview environment in the repository.

## Environment variables

Not applicable: the page and the workflow read no environment variables or secrets.

**Evidence:** `.github/workflows/deploy.yml`, `README.md`, `index.html`
