# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels, like Google Maps. These pages are the single source of the diagrams; [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The site as one box, its users and the external systems it uses | Everyone |
| 2 | [Container](02-container.md) | The runnable and deployable parts and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Showcase Page | Developers |
| 4 | [Code](04-code.md) | Domain model, if there is one | Developers (only where it helps) |
| + | [Deployment](05-deployment.md) | Where the containers run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. Each diagram has at most about 15 to 20 elements.
5. Names are the same in every level, in arc42, in the ADRs and in the RTM. The names list is in [Level 1](01-system-context.md#elements).
6. Only what exists: every element and arrow is backed by a file, an element in the HTML or a workflow step.

## Names used everywhere

| Name | Kind |
|------|------|
| Visitor | Person |
| Site owner | Person |
| Nasema Pharmacy Showcase Site | Software system |
| Showcase Page | Container (`index.html`) |
| GitHub Pages Site | Container |
| Deploy Workflow | Container (`.github/workflows/deploy.yml`) |
| Navigation Bar, Menu Script, Content Sections, Inline Styles, Map Frame | Components of the Showcase Page |
| GitHub | External system |
| Google Maps | External system |
| LinkedIn | External system |
| Mail Client | External system |
