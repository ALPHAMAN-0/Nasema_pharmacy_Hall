# C4 Level 3: Component, Showcase Page

This diagram zooms into the Showcase Page. The page has no separate modules; the components are regions of `index.html` and its inline CSS and script. It is for developers.

## Showcase Page

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    maps["<b>Google Maps</b><br/>[External System]"]
    subgraph page ["Showcase Page [Container: HTML5, inline CSS and JavaScript]"]
        nav["<b>Navigation Bar</b><br/>[Component: HTML]<br/>Brand, section links and mobile menu button"]
        menu["<b>Menu Script</b><br/>[Component: inline JavaScript]<br/>Opens and closes the mobile menu"]
        content["<b>Content Sections</b><br/>[Component: HTML]<br/>Hero, Why, Story, Who, Tech, How it's built, Screens, Location and Contact"]
        styles["<b>Inline Styles</b><br/>[Component: inline CSS]<br/>Design tokens, layout and responsive rules"]
        map["<b>Map Frame</b><br/>[Component: iframe]<br/>Embeds the pharmacy location, loaded lazily"]
    end

    visitor -->|"Taps the menu button and links<br/>[DOM events]"| nav
    menu -->|"Toggles the open class and aria-expanded<br/>[DOM]"| nav
    nav -->|"Jumps to a section by its id<br/>[HTML anchor]"| content
    styles -->|"Lays out and styles<br/>[CSS]"| content
    content -->|"Contains the location embed"| map
    map -->|"Loads map tiles using<br/>[HTTPS]"| maps

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor c4person
    class nav,menu,content,styles,map c4component
    class maps c4external
    style page fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Navigation Bar | Component | HTML | Brand link, section links and the menu button | `index.html` (`<header class="nav">`) |
| Menu Script | Component | Inline JavaScript | Toggles the `open` class and `aria-expanded` on the nav links, and closes the menu after a link tap | `index.html` (last `<script>`) |
| Content Sections | Component | HTML | Page sections in order, each with an `id` the nav links point to | `index.html` (`<main id="top">`) |
| Inline Styles | Component | Inline CSS | Design tokens in `:root`, the layout grid, the 860px breakpoint and the reduced-motion rule | `index.html` (`<style>`) |
| Map Frame | Component | iframe | Google Maps embed in the Location section, with `loading="lazy"` | `index.html` (`#location`) |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Navigation Bar | Taps the menu button and section links | DOM events |
| Menu Script | Navigation Bar | Toggles the open state of the links | DOM |
| Navigation Bar | Content Sections | Jumps to a section by its id | HTML anchor |
| Inline Styles | Content Sections | Lays out and styles the sections | CSS |
| Content Sections | Map Frame | Contains the location embed | HTML |
| Map Frame | Google Maps | Loads map tiles | HTTPS |

**Evidence:** `index.html`

Not applicable: the Deploy Workflow and the GitHub Pages Site have no components of their own (see [Level 2](02-container.md)).
