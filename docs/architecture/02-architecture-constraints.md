# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| The site is plain HTML, CSS and JavaScript. No framework and no build step. | `README.md`, `index.html` |
| Hosting is GitHub Pages, deployed by GitHub Actions. | `.github/workflows/deploy.yml` |
| `index.html` must sit at the repo root, because the workflow uploads the root as the Pages artifact. | `README.md`, `.github/workflows/deploy.yml` |
| The location map needs internet access. It only renders when the page is served online, not from a local file. | `README.md` |

## Organisational constraints

| Constraint | Source |
|------------|--------|
| The README calls this folder a deploy bundle for a separate site repo. The app's source lives in another repository. | `README.md` |
| The app is described as not open source, with no public download. | `README.md` |

## Conventions

- Design values are CSS custom properties in the `:root` block of `index.html`.
- Each page section is a `<section>` with an `id`. Each nav link points to one of these ids.
- Icons are inline SVG or emoji. No icon library is used.
