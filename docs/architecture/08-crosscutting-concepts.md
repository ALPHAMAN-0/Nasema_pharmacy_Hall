# 8. Crosscutting concepts

| Concept | How it is handled |
|---------|-------------------|
| Authentication and authorisation | Not applicable: the page has no login and no protected content. |
| Validation | Not applicable: the page has no forms. Contact is by `mailto` link. |
| Error handling | Not applicable: no runtime code calls a server. The script only toggles the menu. |
| Logging and monitoring | Not applicable: no logging code. GitHub Pages and Actions keep their own logs. |
| Persistence | Not applicable: no database, no local storage, no cookies set by the page. |
| Internationalisation | The page is marked `lang="en"`. It has no translation layer. Currency symbols appear in the text. |
| Styling | CSS custom properties in `:root` hold colours, radius, shadow and font stacks. Layout uses CSS grid and media queries. |
| Accessibility | A skip link, labelled menu button, `aria-label` on the logo link, and a `prefers-reduced-motion` rule. Mock-up frames are `aria-hidden`. |
| Third-party content | A Google Maps iframe with `loading="lazy"` and a referrer policy. |
| Secrets | None in the repo. The page has no keys and the workflow uses only GitHub-provided permissions. |
