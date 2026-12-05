# Requirements traceability matrix

Requirements come from `README.md` or are inferred from the code (marked "Inferred from code"). The repo has no issue tracker or requirements file.

**Status legend**

- `Implemented`: the code does what the requirement says.
- `Partial`: the code does part of it.
- `Not implemented`: described in the docs but missing in code.
- `Unverified`: cannot tell from static reading.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show a single-page showcase of the Nasema Pharmacy app. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-static-single-file-site-without-build.md) | `index.html` | None (no automated test) | Implemented |
| FR-02 | Provide nav links to each section, and a mobile menu toggle. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-03 | Show mock-up previews of the app's sell, inventory, dashboard, medicines and prescription screens. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-04 | Show a map of the pharmacy location. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-google-maps-iframe-for-location.md) | `index.html` | None (no automated test) | Implemented |
| FR-05 | Give visitors email and LinkedIn links to contact the builder. | Inferred from code | [§3](../architecture/03-context-and-scope.md) | `index.html` | None (no automated test) | Implemented |
| FR-06 | Publish the repo root to GitHub Pages on each push to `main`. | `README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-publish-with-github-pages-and-actions.md) | `.github/workflows/deploy.yml` | None (no automated test) | Unverified |
| NFR-01 | Work with no build step, as one static file. | `README.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-static-single-file-site-without-build.md) | `index.html` | None (no automated test) | Implemented |
| NFR-02 | Lay out on narrow and wide screens. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `index.html` | None (no automated test) | Implemented |
| NFR-03 | Respect the reduced-motion setting and provide a skip link. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 9 in total (6 functional, 3 non-functional).
- With automated tests: 0.
- Partial or not implemented: 0 in this repo. FR-06 is unverified because Pages settings cannot be read from the files.

## Gaps

**Requirements without tests**

- All 9 requirements have no automated test.

**Documented features missing from this repo**

- The features described on the page, such as FEFO selling, the prescription gate, the offline catalogue, reports, and the roles model, are the app's features. Their code is not in this repo, so they are not traced here.
- The README mentions "View on GitHub" buttons. `index.html` has no such buttons.
