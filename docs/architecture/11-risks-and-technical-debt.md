# 11. Risks and technical debt

| # | Risk or debt | Evidence | Suggested mitigation |
|---|--------------|----------|----------------------|
| 1 | No automated checks. There are no tests, no HTML validation and no link checks. | No test files or CI checks other than deploy. | Add an HTML validator and a link check to the workflow. |
| 2 | The README mentions "View on GitHub" buttons that are not in the page. | `README.md` (Notes) and `index.html` have no such button. | Update the README, or add the link if it is wanted. |
| 3 | The README says to remove the "View on GitHub" buttons if the app repo is private. The README also says the app is not open source. The two statements conflict. | `README.md` | Clarify the app repo's visibility in the README. |
| 4 | The page depends on Google Maps. It needs internet, and the map is a third-party embed. | `index.html` (map iframe), `README.md` | Keep the text address next to the map, or use a static image. |
| 5 | The contact email and LinkedIn link are in plain HTML. Scrapers can read them. | `index.html` (contact section and footer) | Use a contact form, if this matters. |
| 6 | Pages may publish from this repo as well as from the site repo. The README describes this folder as a bundle for a separate repo. | `.github/workflows/deploy.yml`, `README.md` | Confirm the Pages setting for this repo. |
| 7 | Feature claims on the page (for example FEFO and the prescription gate) cannot be checked in this repo. | `index.html` (features and tech sections) | Link to the app's tests or docs when they are public. |
| 8 | The root holds older notes (`ARCHITECTURE.md`, `CLAUDE.md`, `ShowcasePage.md`, `DeployWorkflow.md`, `Instruction.md`). They are not part of this docs folder. | Repo root listing | Move or remove them after review. |
