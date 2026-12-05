# Documentation index

This folder holds the docs for the Nasema Pharmacy showcase site (the static page in `index.html`).

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture docs, one file per section (sections 1 to 12) |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs), with an index and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

## Docs as code

- Docs live in the repo next to the code they describe.
- Docs are Markdown files. Diagrams are Mermaid blocks that render on GitHub.
- A change to the code and its docs goes in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one.
- Every new requirement gets a row in the RTM.
