# 4. Solution strategy

The strategy is one static page, published by a workflow, with the app's code kept elsewhere.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Easy to update (§1, goal 1) | One `index.html` with inline CSS and JavaScript, no build step | [ADR-0002](../04-adr/0002-static-single-file-site-without-build.md) |
| Free hosting and publish on push (§1, goals 1 and 4) | GitHub Pages, deployed by GitHub Actions on push to `main` | [ADR-0003](../04-adr/0003-publish-with-github-pages-and-actions.md) |
| Keep the portfolio apart from the app (§3) | A separate repository for the page; the app's source stays in its own repository | [ADR-0004](../04-adr/0004-showcase-separate-from-app-source.md) |
| Show the location with no map code (§1) | A lazy-loaded Google Maps iframe in the Location section | [ADR-0005](../04-adr/0005-google-maps-iframe-for-location.md) |
| Narrow and wide screens (§1, goal 2) | CSS grid and media queries; the nav collapses into a menu button at 860px | [§8](08-crosscutting-concepts.md) |
| Accessibility (§1, goal 3) | Skip link, labelled menu button, reduced-motion rule | [§8](08-crosscutting-concepts.md) |

Decomposition: the page is one container made of sections. Each section maps to one entry in the nav bar. See [section 5](05-building-block-view.md).

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `README.md`
