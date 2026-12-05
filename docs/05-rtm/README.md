# Requirements traceability matrix

The requirements come from `README.md`, or they are inferred from the code and marked "Inferred from code". The repository has no issue tracker and no requirements file. Traced against commit `83868a1` (2026-12-06 run).

**Status legend:** `Implemented` (the code does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (cannot tell from static reading) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show a single-page showcase of the Nasema Pharmacy app. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-static-single-file-site-without-build.md), [C4 L2](../03-c4-model/02-container.md) | `index.html` | None (no automated test) | Implemented |
| FR-02 | Provide nav links to each section, and a mobile menu toggle. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md#showcase-page) | `index.html` | None (no automated test) | Implemented |
| FR-03 | Show mock-up previews of the app's sell, inventory, dashboard, medicines and prescription screens. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-04 | Show a map of the pharmacy location. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-google-maps-iframe-for-location.md), [C4 L3](../03-c4-model/03-component.md#showcase-page) | `index.html` | None (no automated test) | Implemented |
| FR-05 | Give visitors email and LinkedIn links to contact the builder. | Inferred from code | [§3](../02-arc42/03-context-and-scope.md), [C4 L1](../03-c4-model/01-system-context.md) | `index.html` | None (no automated test) | Implemented |
| FR-06 | Publish the repository root to GitHub Pages on each push to `main`. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-publish-with-github-pages-and-actions.md), [C4 Deployment](../03-c4-model/05-deployment.md) | `.github/workflows/deploy.yml` | None (no automated test) | Unverified |
| FR-07 | Describe the app's features, tech stack and layers in cards on the page. | Inferred from code | [§1](../02-arc42/01-introduction-and-goals.md), [§5](../02-arc42/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Work with no build step, as one static file. | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-static-single-file-site-without-build.md) | `index.html` | None (no automated test) | Implemented |
| NFR-02 | Lay out on narrow and wide screens. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) | `index.html` | None (no automated test) | Implemented |
| NFR-03 | Respect the reduced-motion setting and provide a skip link. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| NFR-04 | Keep secrets out of the page and the workflow, and make no API calls from script. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§3](../02-arc42/03-context-and-scope.md) | `index.html`, `.github/workflows/deploy.yml` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 11 (7 FR, 4 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 10 / 0 / 0 / 1 / 0 |

## Gaps

- **No automated test:** all 11 requirements. The repository has no test files.
- **Unverified:** FR-06. The Pages source setting cannot be read from the files.
- **Documented features missing from this repository:** the features described on the page (FEFO selling, the prescription gate, the offline catalogue, reports, roles) belong to the app. Their code is not in this repository, so they are not traced here.
- **Stated but missing:** the README mentions "View on GitHub" buttons. `index.html` has no such buttons, so no requirement is traced to them.
