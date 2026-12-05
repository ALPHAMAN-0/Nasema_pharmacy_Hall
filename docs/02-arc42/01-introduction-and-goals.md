# 1. Introduction and goals

The page is a portfolio showcase. It presents the Nasema Pharmacy desktop app, a free app that runs on one low-power Windows PC and works offline. The page explains why the app was built and what it does, and it invites visitors to get in touch for a custom app.

## Requirements overview

- A single-page showcase with a hero, story, target users, feature and tech cards, and the layers of the app (`index.html`). [FR-01](../05-rtm/README.md#functional-requirements), [FR-07](../05-rtm/README.md#functional-requirements)
- A nav bar with links to each section, and a mobile menu (`index.html`). [FR-02](../05-rtm/README.md#functional-requirements)
- Mock-up previews of the sell, inventory, dashboard, medicines and prescription screens (`index.html`). [FR-03](../05-rtm/README.md#functional-requirements)
- A map of the pharmacy location (`index.html`). [FR-04](../05-rtm/README.md#functional-requirements)
- Email and LinkedIn contact links (`index.html`). [FR-05](../05-rtm/README.md#functional-requirements)
- Publishing the repository root to GitHub Pages on each push to `main` (`.github/workflows/deploy.yml`). [FR-06](../05-rtm/README.md#functional-requirements)

The full list is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Maintainability: content changes need one file edit | Editing `index.html` and pushing to `main` publishes a change (README). [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| 2 | Usability: the page reads well on narrow and wide screens | Media queries change the layout at 860px (`index.html`). [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 3 | Accessibility: keyboard and assistive-technology basics | A skip link, a labelled menu button, and a reduced-motion rule (`index.html`) (inferred: the goal is reconstructed from the code). [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| 4 | Portability: runs as a static file with no install | The site is plain files, with no build step (README). [NFR-01](../05-rtm/README.md#non-functional-requirements) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Site owner | Keep the page accurate and deployed. Edit it with one file. |
| Visitor (inferred) | Learn about the app and its builder. |
| Prospective client (inferred) | Get in touch to ask for a custom app. |

**Evidence:** `README.md`, `index.html`
