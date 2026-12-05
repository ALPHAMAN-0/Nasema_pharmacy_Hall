# 10. Quality requirements

The quality goals from [§1](01-introduction-and-goals.md) are turned into scenarios here. None has been measured. Each scenario names its NFR in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> M["Maintainability"]
  Q --> U["Usability"]
  Q --> A["Accessibility"]
  Q --> P["Portability"]
  M --> QS01["QS-01"]
  U --> QS02["QS-02"]
  A --> QS03["QS-03"]
  P --> QS04["QS-04"]
```

## Quality scenarios

Each scenario is source, stimulus, response. Measures are `Target not defined` because the repository states none.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Maintainability | A site owner changes a section in `index.html` and pushes to `main`. The workflow publishes the site with no build step. | Target not defined | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Usability | A visitor opens the page on a phone. The nav collapses into a menu button at 860px wide. | Target not defined | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Accessibility | A visitor with reduced motion set sees no animation or smooth scrolling, and can skip to the content. | Target not defined | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Portability | A visitor opens the page with no internet access. The map does not load, and the rest of the page still shows. | Target not defined | [NFR-01](../05-rtm/README.md#non-functional-requirements), [FR-04](../05-rtm/README.md#functional-requirements) |

**Evidence:** `index.html`, `.github/workflows/deploy.yml`
