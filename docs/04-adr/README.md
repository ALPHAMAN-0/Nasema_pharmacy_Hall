# Architecture Decision Records

This folder records the significant technical decisions of the Nasema Pharmacy showcase site in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-static-single-file-site-without-build.md) | Static single-file site without a build step | accepted | 2026-06-05 |
| [0003](0003-publish-with-github-pages-and-actions.md) | Publish with GitHub Pages through GitHub Actions | accepted | 2026-06-05 |
| [0004](0004-showcase-separate-from-app-source.md) | Keep the showcase separate from the app source | accepted | 2026-06-05 |
| [0005](0005-google-maps-iframe-for-location.md) | Google Maps iframe for the location | accepted | 2026-06-05 |

ADR-0002 to ADR-0005 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. Their dates are the first git commit that holds the evidence. ADR-0001 replaces the earlier Nygard-format record `0001-record-architecture-decisions.md`.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or open a pull request with the code change).
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
