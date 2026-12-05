# 2. Architecture constraints

Constraints that limit how the site can be built, hosted and changed.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The site is plain HTML, CSS and JavaScript. No framework, no package manager and no build step. | No manifest or lock file in the repository. `README.md`, `index.html` |
| Hosting is GitHub Pages, deployed by GitHub Actions on push to `main`. | `.github/workflows/deploy.yml` |
| `index.html` must sit at the repository root, because the workflow uploads the root (`path: '.'`) as the Pages artifact. | `.github/workflows/deploy.yml`, `README.md` |
| The location map needs internet access and renders only when the page is served online, not from a local file. | `README.md`, `index.html` (map iframe) |
| The page is marked `lang="en"`. Its copy is in English. | `index.html` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The README calls this folder a deploy bundle for a separate site repository. The app's source lives in another repository. | `README.md` |
| The README says the app is not open source and has no public download. | `README.md` |

## Conventions

- Design values are CSS custom properties in the `:root` block of `index.html`.
- Each page section is a `<section>` with an `id`. Each nav link points to one of these ids.
- Icons are inline SVG or emoji. No icon library is used.

**Evidence:** `index.html`, `README.md`, `.github/workflows/deploy.yml`
