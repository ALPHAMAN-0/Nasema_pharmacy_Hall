# 3. Context and scope

## Business context

- **Visitors** open the page in a browser to learn about the Nasema Pharmacy app and its builder.
- **Repository maintainers** edit `index.html` and push to `main` to change the content.
- The page points visitors to email and LinkedIn for a custom app.

## Technical context

- The browser loads `index.html` from GitHub Pages.
- The browser loads a Google Maps iframe for the location section.
- Email and LinkedIn links open in the visitor's mail client or in a new browser tab.
- GitHub Actions publishes the repo root to GitHub Pages on each push to `main`.

```mermaid
flowchart LR
  Visitor["Visitor browser"] -->|loads page| Site["GitHub Pages site"]
  Site -->|iframe| Maps["Google Maps embed"]
  Site -->|mailto and link| Contact["Email and LinkedIn"]
  Maintainer["Repository maintainer"] -->|edit and push to main| Repo["This Git repository"]
  Repo -->|deploy.yml| Site
```

## Scope

In scope: the static page, its inline CSS and JavaScript, and the Pages workflow.

Out of scope: the desktop app itself, its database, and its features. The page describes them, but their code is not in this repo.
