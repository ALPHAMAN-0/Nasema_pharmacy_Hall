# Nasema Pharmacy showcase site: documentation

The repository is the static showcase page for the Nasema Pharmacy desktop app, a free offline point-of-sale app for small pharmacies. The site is one HTML file, `index.html`, published with GitHub Pages through GitHub Actions. The app's own code is in another repository.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

Outside `docs/`, the repository root holds older notes that this run did not change: [README.md](../README.md) (deploy steps and notes), [ARCHITECTURE.md](../ARCHITECTURE.md), [CLAUDE.md](../CLAUDE.md), [DeployWorkflow.md](../DeployWorkflow.md), [ShowcasePage.md](../ShowcasePage.md) and [Instruction.md](../Instruction.md). Those files are not part of this documentation set.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `83868a1` | Whole repository: migrated from the 2026-12-05 layout (arc42, ADRs and RTM) to the five pillars |
