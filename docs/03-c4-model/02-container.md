# C4 Level 2: Container, Nasema Pharmacy Showcase Site

This diagram zooms into the showcase site. It shows the three containers that make it up: the page, the hosting and the deploy workflow. It is for technical readers.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    owner(["<b>Site owner</b><br/>[Person]"])
    github["<b>GitHub</b><br/>[External System]<br/>Repository and GitHub Actions"]
    maps["<b>Google Maps</b><br/>[External System]"]
    mail["<b>Mail Client</b><br/>[External System]"]
    subgraph boundary ["Nasema Pharmacy Showcase Site [Software System]"]
        page["<b>Showcase Page</b><br/>[Container: HTML5, inline CSS and JavaScript]<br/>Renders all sections, the nav bar and the mobile menu"]
        pages["<b>GitHub Pages Site</b><br/>[Container: GitHub Pages static hosting]<br/>Serves the repository root over HTTPS"]
        deploy["<b>Deploy Workflow</b><br/>[Container: GitHub Actions workflow]<br/>Publishes the repository root on each push to main"]
    end

    owner -->|"Pushes to main using<br/>[Git over HTTPS]"| github
    github -->|"Starts on push to main using<br/>[GitHub Actions]"| deploy
    deploy -->|"Uploads the root and deploys it using<br/>[GitHub Pages actions]"| pages
    visitor -->|"Requests the page using<br/>[HTTPS]"| pages
    pages -->|"Serves index.html to the browser using<br/>[HTTPS]"| page
    page -->|"Loads the map in an iframe using<br/>[HTTPS]"| maps
    page -->|"Opens a message draft using<br/>[mailto]"| mail

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,owner c4person
    class page,pages,deploy c4container
    class github,maps,mail c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Showcase Page | Container | HTML5, inline CSS and JavaScript (`index.html`) | The whole site in one file |
| GitHub Pages Site | Container | GitHub Pages | Serves the repository root from `main` |
| Deploy Workflow | Container | GitHub Actions (`.github/workflows/deploy.yml`) | Uploads the root as a Pages artifact and deploys it |
| GitHub | External system | GitHub | Repository, workflow runner and Pages deploy API |
| Google Maps | External system | Google Maps embed | Map tiles for the Location section |
| Mail Client | External system | The visitor's email app | Handles the `mailto:` link |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Site owner | GitHub | Pushes commits to `main` | Git over HTTPS |
| GitHub | Deploy Workflow | Starts the workflow on push to `main` | GitHub Actions |
| Deploy Workflow | GitHub Pages Site | Uploads the repository root and deploys it | GitHub Pages actions |
| Visitor | GitHub Pages Site | Requests the page | HTTPS |
| GitHub Pages Site | Showcase Page | Serves `index.html` | HTTPS |
| Showcase Page | Google Maps | Loads the location map in an iframe | HTTPS |
| Showcase Page | Mail Client | Opens a draft from the Contact section | mailto |

No component diagram for Deploy Workflow: it is one job with four steps (see [arc42 section 7](../02-arc42/07-deployment-view.md)). No component diagram for GitHub Pages Site: it is static hosting with no code of its own.

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `README.md`
