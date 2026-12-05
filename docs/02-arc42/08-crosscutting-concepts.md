# 8. Crosscutting concepts

Concepts that cut across the page. Each row says how the code handles it, or that the concept does not apply.

| Concept | How it is handled |
|---------|-------------------|
| Authentication and authorisation | Not applicable: the page has no login and no protected content. |
| Validation | Not applicable: the page has no forms. Contact is by `mailto:` and LinkedIn links. |
| Error handling | Not applicable: the script calls no server and only toggles the menu. |
| Logging and monitoring | Not applicable: no logging code. GitHub Pages and Actions keep their own logs. |
| Persistence | Not applicable: no database, no `localStorage`, no cookies set by the page. |
| Internationalisation | The page is marked `lang="en"`. It has no translation layer. |
| Styling | CSS custom properties in `:root` hold colours, radius, shadow and font stacks. Layout uses CSS grid and a media query at 860px. |
| Accessibility | A skip link to `#why`, a labelled menu button with `aria-expanded`, `aria-label` on the logo link, and a `prefers-reduced-motion` rule that turns off animation and smooth scrolling. Decorative mock-up frames are `aria-hidden`. |
| Third-party content | One Google Maps iframe with `loading="lazy"` and `referrerpolicy="no-referrer-when-downgrade"`. |
| Secrets | None in the current repository. The page has no keys, and the workflow uses only GitHub-provided permissions. See [§11](11-risks-and-technical-debt.md) for the git history. |
| Testing | No automated tests. See [§11](11-risks-and-technical-debt.md). |

**Evidence:** `index.html`, `.github/workflows/deploy.yml`
