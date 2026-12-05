# arc42 architecture documentation

The repository is the static showcase site for the Nasema Pharmacy desktop app. The whole site is one HTML file, `index.html`, with inline CSS and JavaScript, and it has no build step. A GitHub Actions workflow, `.github/workflows/deploy.yml`, publishes the repository root to GitHub Pages on each push to `main`. The app itself is not in this repository.

The C4 diagrams live in [03-c4-model](../03-c4-model/README.md), the decisions in [04-adr](../04-adr/README.md) and the requirements in [05-rtm](../05-rtm/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A portfolio page for the app: what it shows, who reads it, and four quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Plain HTML, CSS and JavaScript; GitHub Pages hosting; no build step. |
| 3 | [Context and scope](03-context-and-scope.md) | Visitors, the site owner, and the external systems the page touches. |
| 4 | [Solution strategy](04-solution-strategy.md) | Static file, Pages through Actions, separate repository, Google Maps embed. |
| 5 | [Building block view](05-building-block-view.md) | The page's regions in `index.html`, and the deploy workflow. |
| 6 | [Runtime view](06-runtime-view.md) | The mobile menu, a publish, and a map load. |
| 7 | [Deployment view](07-deployment-view.md) | No build; the workflow's four steps; no environment variables. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Accessibility, styling, third-party content, and what does not apply. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The five ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and four scenarios, none measured. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No tests, a git history with removed auto-run code, unclear app-repo visibility, and more. |
| 12 | [Glossary](12-glossary.md) | Terms used in the docs and in the page. |

## Quick tour

Read §1, §3, §4 and §5 for a ten-minute overview. Then open [C4 Level 2](../03-c4-model/02-container.md) for the picture.

**Evidence:** `index.html`, `README.md`, `.github/workflows/deploy.yml`
