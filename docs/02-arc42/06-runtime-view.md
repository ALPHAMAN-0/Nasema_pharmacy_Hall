# 6. Runtime view

Three scenarios matter: a visitor uses the mobile menu, the owner publishes a change, and a visitor loads the map.

## Scenario 1: visitor uses the mobile menu

A visitor on a narrow screen opens the menu, taps a section, and the menu closes. The menu script (`index.html`, last `<script>`) toggles the `open` class and `aria-expanded` on the nav links, and removes the class when a link is tapped.

```mermaid
sequenceDiagram
  participant V as Visitor
  participant P as Showcase Page
  V->>P: Open the page
  P-->>V: Render sections and nav bar
  V->>P: Tap the menu button
  P->>P: Toggle the open class and aria-expanded
  V->>P: Tap a nav link
  P->>P: Remove the open class; browser scrolls to the section
```

## Scenario 2: site owner publishes a change

A push to `main` runs the deploy workflow, which uploads the root and deploys it to GitHub Pages (`.github/workflows/deploy.yml`). The workflow has a concurrency group named `pages` that queues deploys without cancelling them.

```mermaid
sequenceDiagram
  participant O as Site owner
  participant G as GitHub
  participant W as Deploy Workflow
  participant S as GitHub Pages Site
  O->>G: Push commit to main
  G->>W: Start deploy job
  W->>W: Checkout repository and configure Pages
  W->>W: Upload repository root as Pages artifact
  W->>S: Deploy the artifact
  S-->>O: Site updated
```

## Scenario 3: visitor loads the location map

The Location section holds an iframe with `loading="lazy"`, so the browser loads the map when it is near the viewport (`index.html`, `#location`). The map is a Google Maps embed, and it needs internet access.

```mermaid
sequenceDiagram
  participant V as Visitor
  participant P as Showcase Page
  participant M as Google Maps
  V->>P: Scroll to the Location section
  P->>M: Load iframe (lazy loading)
  M-->>P: Map tiles
  P-->>V: Show map
```

**Evidence:** `index.html`, `.github/workflows/deploy.yml`
