# C4 Level 1: System Context, Nasema Pharmacy Showcase Site

This diagram shows the showcase site as one box, the two people who use it and the external systems it depends on. It is for everyone.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Reads about the Nasema Pharmacy app and its builder"])
    owner(["<b>Site owner</b><br/>[Person]<br/>Edits the page and pushes changes to main"])
    site["<b>Nasema Pharmacy Showcase Site</b><br/>[Software System]<br/>Presents the Nasema Pharmacy desktop app and offers contact"]
    github["<b>GitHub</b><br/>[External System]<br/>Hosts the repository, runs GitHub Actions and publishes GitHub Pages"]
    maps["<b>Google Maps</b><br/>[External System]<br/>Renders the map of the pharmacy location"]
    linkedin["<b>LinkedIn</b><br/>[External System]<br/>Public profile of the builder"]
    mail["<b>Mail Client</b><br/>[External System]<br/>The visitor's installed email app"]

    visitor -->|"Reads the showcase using<br/>[HTTPS]"| site
    visitor -->|"Opens the profile using<br/>[HTTPS]"| linkedin
    visitor -->|"Opens a message draft using<br/>[mailto]"| mail
    owner -->|"Pushes commits to main using<br/>[Git over HTTPS]"| github
    github -->|"Deploys the repository root as the site using<br/>[GitHub Actions and Pages]"| site
    site -->|"Loads the location map in an iframe using<br/>[HTTPS]"| maps

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,owner c4person
    class site c4system
    class github,maps,linkedin,mail c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Web browser | Reads the page, uses the menu, views the map, contacts the builder |
| Site owner | Person | Git | Edits `index.html` and pushes to `main` |
| Nasema Pharmacy Showcase Site | Software system | Static HTML, CSS and JavaScript on GitHub Pages | The whole site: one page with its sections |
| GitHub | External system | GitHub, GitHub Actions, GitHub Pages | Hosts the repository, runs the deploy workflow and publishes the site |
| Google Maps | External system | Google Maps embed | Map of the pharmacy location, shown in an iframe |
| LinkedIn | External system | Web profile | Profile page that the Contact section links to |
| Mail Client | External system | The visitor's email app | Opens a draft from the `mailto:` link |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Nasema Pharmacy Showcase Site | Reads the showcase | HTTPS |
| Visitor | LinkedIn | Opens the profile in a new tab | HTTPS |
| Visitor | Mail Client | Opens a message draft from the Contact section | mailto |
| Site owner | GitHub | Pushes commits to `main` | Git over HTTPS |
| GitHub | Nasema Pharmacy Showcase Site | Deploys the repository root as the site | GitHub Actions and Pages |
| Nasema Pharmacy Showcase Site | Google Maps | Loads the location map | HTTPS (iframe) |

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `README.md`
