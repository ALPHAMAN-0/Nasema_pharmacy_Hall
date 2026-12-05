# 5. Building block view

The site is one container. Its building blocks are regions of `index.html`, plus the deploy workflow.

## Level 1: whitebox of the whole system

The system is one page and one workflow that publishes it. See [C4 Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Showcase Page | The whole site: markup, styles and script in one file | `index.html` |
| Deploy Workflow | Publishes the repository root to GitHub Pages | `.github/workflows/deploy.yml` |
| GitHub Pages Site | Serves the root over HTTPS; no code of its own | Not applicable: hosting only |

## Level 2: inside the Showcase Page

The page is described in [C4 Level 3](../03-c4-model/03-component.md#showcase-page).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Navigation Bar | Brand link, section links and the mobile menu button | `index.html` (`<header class="nav">`) |
| Menu Script | Opens and closes the mobile menu | `index.html` (last `<script>`) |
| Content Sections | Hero, Why, Story, Who, Tech, How it's built, Screens, Location and Contact | `index.html` (`<main id="top">`) |
| Inline Styles | Design tokens, layout grid, responsive rules, reduced motion | `index.html` (`<style>`) |
| Map Frame | Google Maps embed for the Location section | `index.html` (`#location`) |

Section anchors, in page order: `#why`, `#story`, `#who`, `#tech`, `#how`, `#screens`, `#location`, `#contact`. The nav bar links to all of them except `#how`, which the nav does not list. The footer links to `#screens` and `#contact`.

## Important interfaces

- Nav links to section ids (`#why` to `#contact`) are the only internal interface.
- The Pages artifact is the repository root, uploaded by the workflow with `path: '.'`.

**Evidence:** `index.html`, `.github/workflows/deploy.yml`
