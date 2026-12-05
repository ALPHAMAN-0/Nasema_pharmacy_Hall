# 12. Glossary

| Term | Meaning |
|------|---------|
| ADR | Architecture Decision Record: a short note that records one decision. See [04-adr](../04-adr/README.md). |
| arc42 | A template for architecture documentation, with twelve sections. This folder follows it. |
| C4 model | A way to draw architecture at four zoom levels: context, container, component and code. See [03-c4-model](../03-c4-model/README.md). |
| Container (C4) | Something that runs or stores data on its own: here, the Showcase Page, the GitHub Pages Site and the Deploy Workflow. Not the same as a Docker container. |
| Deploy Workflow | The GitHub Actions workflow in `.github/workflows/deploy.yml`. |
| Electron | A framework that packages a web UI as a desktop app. The app uses it; this repository does not. (Described on the page only.) |
| FEFO | First expiry, first out: the app sells the stock that expires first. (Described on the page only.) |
| GitHub Actions | GitHub's workflow system. It runs the deploy workflow. |
| GitHub Pages | GitHub's static hosting. It serves the repository root from `main`. |
| Inline script | JavaScript inside a `<script>` tag in `index.html`. |
| IPC | Inter-process communication: the app uses it between its UI and its data layer. (Described on the page only.) |
| MADR | Markdown Architectural Decision Records, the ADR format used in [04-adr](../04-adr/README.md). |
| Mermaid | A text format for diagrams that GitHub renders. The diagrams in these docs use it. |
| POS | Point of sale: the sell screen of the app. (Described on the page only.) |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| Rx | Prescription. Rx-only medicines need a verified prescription. (Described on the page only.) |
| SQLite | A file-based database. The app uses it. (Described on the page only.) |

**Evidence:** `index.html`, `README.md`, `.github/workflows/deploy.yml`
