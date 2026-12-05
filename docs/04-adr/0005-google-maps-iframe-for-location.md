---
status: accepted
date: 2026-06-05
decision-makers: project maintainers
---

# Google Maps iframe for the location

## Context and Problem Statement

The page says the app runs at a real pharmacy and shows where. The map should be easy to add and need no map code of its own. Which map approach should the Location section use?

## Decision Drivers

* No map code or API key to maintain.
* The page should stay fast; the map should load only when it is near the viewport.

## Considered Options

* A Google Maps embed in an iframe
* A static map image
* A map library with OpenStreetMap tiles

## Decision Outcome

Chosen option: "A Google Maps embed in an iframe", because it shows the location with no map code of its own and no API key, and the iframe can load lazily.

### Consequences

* Good, because no map code or API key is needed.
* Good, because the map loads only when it is near the viewport (`loading="lazy"`).
* Bad, because the map does not load offline or from a local file.
* Bad, because Google can change or limit the embed.

### Confirmation

`index.html` has one iframe in the `#location` section with `loading="lazy"` and `referrerpolicy="no-referrer-when-downgrade"`, and a link to the same map in a new tab. The repository has no map key or map script.

## Pros and Cons of the Options

### Static map image

* Good, because it makes no third-party request and works offline.
* Bad, because it needs an image file and an update when the map changes.
* Neutral, because the repository has no map image (inferred as the reason it was not chosen).

### Map library with OpenStreetMap tiles

* Good, because the tiles are open and the map is interactive.
* Bad, because it needs a script and tile requests.
* Bad, because it is more code for one marker (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html` (Location section). The Location section first appears in commit `fb32e9e` (2026-06-05). The original reasoning was not recorded; points marked (inferred) are reconstructed.
