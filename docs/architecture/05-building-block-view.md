# 5. Building block view

## Level 1

```mermaid
flowchart TD
  Page["Showcase page"] --> Head["Head and inline CSS"]
  Page --> Body["Body sections"]
  Page --> Script["Inline script for menu toggle"]
  Workflow["Pages workflow"] -->|publishes root| Page
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Showcase page | The whole site: markup, styles and script in one file. | `index.html` |
| Head and inline CSS | Metadata, design tokens and layout rules. | `index.html` (`<head>` and `<style>`) |
| Body sections | Content sections shown in order. | `index.html` (`<main>`) |
| Inline script | Opens and closes the mobile nav menu. | `index.html` (last `<script>`) |
| Pages workflow | Publishes the repo root to GitHub Pages. | `.github/workflows/deploy.yml` |

## Level 2: body sections of `index.html`

| Section | Anchor | Responsibility | Approx. lines |
|---------|--------|----------------|---------------|
| Nav bar | (header) | Brand, nav links, mobile menu button. | 207 to 231 |
| Hero | (top) | Summary and call-to-action buttons. | 233 to 277 |
| Why | `#why` | Why the app was built. | 279 to 302 |
| Story | `#story` | How the app grew. | 304 to 316 |
| Who | `#who` | Target users: owner, staff, patients. | 318 to 336 |
| Features | (none) | Feature cards. | 338 to 350 |
| Tech | `#tech` | Tech stack cards. | 352 to 366 |
| How it's built | `#how` | Four layer cards. | 368 to 381 |
| Screens | `#screens` | Mock-up previews of the app. | 383 to 532 |
| Location | `#location` | Google Maps iframe and location facts. | 534 to 553 |
| Contact | `#contact` | Email and LinkedIn links. | 555 to 577 |
| Footer | (footer) | Copyright line and links. | 580 to 590 |

Line numbers are from the current `index.html` and will drift as the file changes.
