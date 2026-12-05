# 3. Context and scope

The page sits between its visitors, the site owner who edits it, GitHub, which hosts and publishes it, and a few external services it links to or embeds.

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Visitor | Page requests and taps on the menu, sections and links | The rendered page: sections, nav bar and mobile menu |
| Site owner | Commits pushed to `main` | The published site after the deploy workflow runs |
| Prospective client | Email or a LinkedIn message, started from the Contact section | Contact with the builder (outside this system) |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Page delivery | HTML over HTTPS | GitHub Pages |
| Site publish | Git push, then GitHub Actions and Pages deploy | GitHub |
| Map | Google Maps embed in an iframe (`loading="lazy"`) | HTTPS |
| Contact | `mailto:` link and a LinkedIn link | The visitor's email app and browser |

The page reads no environment variables and calls no API from script (no `fetch`, no storage, no forms).

## Scope

In scope: the static page, its inline CSS and JavaScript, the Pages deploy workflow, and the docs in `docs/`.

Out of scope: the desktop app itself, its database and its features. The page describes them, but their code is not in this repository.

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `README.md`
