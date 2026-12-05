# C4 Deployment diagram, Nasema Pharmacy Showcase Site

This supplementary diagram shows where the containers run: the build-and-upload runner, GitHub Pages and the visitor's browser. It is for developers and operators.

```mermaid
flowchart TB
    subgraph runner ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        deployI["<b>Deploy Workflow</b><br/>[Container: GitHub Actions job deploy]"]
        artifact["Pages artifact (repository root)<br/>[Artifact]"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: GitHub-managed static hosting]"]
        pagesI["<b>GitHub Pages Site</b><br/>[Container: GitHub Pages]"]
    end
    subgraph browser ["Visitor's browser [Deployment node: visitor device]"]
        pageI["<b>Showcase Page</b><br/>[Container: HTML5, inline CSS and JavaScript]"]
    end

    deployI -->|"Uploads the artifact using<br/>[actions/upload-pages-artifact]"| artifact
    artifact -->|"Deploys using<br/>[actions/deploy-pages, HTTPS]"| pagesI
    pagesI -->|"Serves index.html using<br/>[HTTPS]"| pageI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class deployI,pagesI,pageI c4container
    class artifact c4artifact
    style runner fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style browser fill:none,stroke:#444444
```

Legend addition: the dashed box is the artifact (the uploaded repository root). The runner, Pages and browser are deployment nodes.

## Elements

| Element | Type | Technology | Where it runs |
|---------|------|------------|---------------|
| Deploy Workflow | Container | GitHub Actions job `deploy` | GitHub Actions runner `ubuntu-latest` |
| Pages artifact | Artifact | Repository root, path `.` | Uploaded by the workflow |
| GitHub Pages Site | Container | GitHub Pages | GitHub-managed static hosting |
| Showcase Page | Container | `index.html` | The visitor's browser |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Deploy Workflow | Pages artifact | Uploads the repository root | `actions/upload-pages-artifact@v3` |
| Pages artifact | GitHub Pages Site | Deploys the artifact | `actions/deploy-pages@v4`, HTTPS |
| GitHub Pages Site | Showcase Page | Serves `index.html` | HTTPS |

The workflow runs on a push to `main` or on a manual run. Pages must be set to the GitHub Actions source (see [arc42 section 7](../02-arc42/07-deployment-view.md)). Whether this repository's Pages site is enabled cannot be read from the files (inferred).

**Evidence:** `.github/workflows/deploy.yml`, `README.md`
