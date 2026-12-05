# 6. Runtime view

## Scenario 1: visitor opens the page and uses the mobile menu

```mermaid
sequenceDiagram
  participant V as Visitor
  participant P as Browser with index.html
  V->>P: Open the page
  P-->>V: Render sections and nav bar
  V->>P: Tap the menu button
  P->>P: Toggle the open class on the nav links
  V->>P: Tap a nav link
  P->>P: Close the menu and scroll to the section
```

## Scenario 2: maintainer publishes a change

```mermaid
sequenceDiagram
  participant M as Maintainer
  participant G as GitHub
  participant A as GitHub Actions
  participant S as GitHub Pages
  M->>G: Push commit to main
  G->>A: Start deploy.yml
  A->>A: Checkout repo and configure Pages
  A->>A: Upload repo root as Pages artifact
  A->>S: Deploy the artifact
  S-->>M: Site updated
```

## Scenario 3: visitor views the location

```mermaid
sequenceDiagram
  participant V as Visitor
  participant P as Browser with index.html
  participant M as Google Maps
  V->>P: Scroll to the Location section
  P->>M: Load iframe (lazy loading)
  M-->>P: Map tiles
  P-->>V: Show map
```
