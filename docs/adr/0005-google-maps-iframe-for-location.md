# ADR-0005: Google Maps iframe for the location

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The page says the app runs at a real pharmacy, and it shows where. The map should be easy to add and need no code of its own. The `index.html` file has an iframe with lazy loading and a referrer policy.

## Decision
We embed a Google Maps page in an iframe in the Location section. The iframe uses `loading="lazy"` and `referrerpolicy="no-referrer-when-downgrade"`. We also link to the same map in a new tab.

## Alternatives Considered
### Alternative 1: Static map image
- **Pros**: No third-party request. Works offline.
- **Cons**: Needs an image file and an update when the map changes.
- **Why not**: (inferred) The repo has no image of a map.

### Alternative 2: Map library with OpenStreetMap tiles
- **Pros**: Open tiles. Interactive.
- **Cons**: Needs a script and tile requests.
- **Why not**: (inferred) More code for one marker.

## Consequences
### Positive
- No map code or API key is needed.
- The map loads only when it is near the viewport.

### Negative
- The map does not load offline or from a local file.

### Risks
- Google can change or limit the embed.
