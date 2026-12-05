# 4. Solution strategy

| Choice | Why | Record |
|--------|-----|--------|
| One static `index.html` with inline CSS and JavaScript, no build step | Easy to edit and open locally. Nothing to compile. | [ADR-0002](../adr/0002-static-single-file-site-without-build.md) |
| Publish with GitHub Pages through GitHub Actions | Free hosting. Deploys on every push to `main`. | [ADR-0003](../adr/0003-publish-with-github-pages-and-actions.md) |
| Keep the showcase apart from the app's source | The page is a portfolio. The app's code lives in its own repo. | [ADR-0004](../adr/0004-showcase-separate-from-app-source.md) |
| Embed a Google Maps iframe for the location | Shows the location with no map code of its own. | [ADR-0005](../adr/0005-google-maps-iframe-for-location.md) |

The page is built from sections. Each section maps to one entry in the nav bar. See [section 5](05-building-block-view.md).
