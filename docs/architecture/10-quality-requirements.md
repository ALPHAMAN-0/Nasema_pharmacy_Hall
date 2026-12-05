# 10. Quality requirements

## Quality tree

- Quality
  - Maintainability
    - Content changes need one file edit.
  - Usability
    - Works on narrow and wide screens.
  - Accessibility
    - Keyboard skip link and labelled controls.
  - Portability
    - Runs as a static file, with no install.
  - Cost
    - Hosting is free.

## Quality scenarios

These are scenarios to check against the code. None has been measured.

| ID | Scenario | Source in code | Status |
|----|----------|----------------|--------|
| QS-01 | A maintainer changes a section and pushes to `main`. The site updates with no build step. | `.github/workflows/deploy.yml`, `index.html` | Designed. Not measured. |
| QS-02 | A visitor opens the page on a phone. The nav collapses into a menu button. | `index.html` (media query at 860px) | Designed. Not measured. |
| QS-03 | A visitor with reduced motion set sees no animation or smooth scrolling. | `index.html` (`prefers-reduced-motion` rule) | Designed. Not measured. |
| QS-04 | A visitor opens the page with no internet. The map does not load, and the rest of the page still shows. | `index.html` (map iframe) | Designed. Not measured. |
