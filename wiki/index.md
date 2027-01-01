# WibbleWorks Wiki

Wibble.Works is Chris Edwards' static marketing and landing site for products (TeamAgent, invntri.xyz, Flowport), consultancy (data strategy, architecture, governance, lakehouses, AI readiness for pharma R&D, IT data teams and NHS data leaders) and training courses. It is handwritten HTML/CSS/JS with no build step or framework, served verbatim by GitHub Pages at `wibble.works` (CNAME + `.nojekyll`). Training cards redirect via small local HTML pages to separate interactive course repos under `wibbleworks.github.io`.

## Concepts

| Page | Description |
|---|---|
| [Site structure](entities/concepts/site-structure.md) | `index.html` sections/anchors, `legal.html`, shared header/footer, `main.js` behaviours |
| [Training course sub-sites](entities/concepts/training-subsites.md) | Redirect folders, target course repos, and the course catalogue |
| [Brand, palette and design rules](entities/concepts/brand-and-design.md) | CSS tokens, fonts, component classes, responsive and accessibility rules |
| [Content, placeholders and gaps](entities/concepts/content-and-gaps.md) | Explicit placeholder copy, cookie-storage conflict, missing tooling |

## Tools

| Page | Description |
|---|---|
| [Static hosting and tooling](entities/tools/static-hosting-and-tooling.md) | GitHub Pages deployment, CNAME/.nojekyll, asset layout, editing workflow |

## Open questions / gaps

- Replace placeholder legal/contact/footer copy (date, address, retention, ICO link, booking link) before treating the site as production-final.
- Resolve cookie policy wording vs `localStorage` implementation in `main.js`.
- Confirm TeamAgent details and Flowport launch status/copy when available.
- Decide whether analytics will ever be added (and if so, update the cookie banner and policy).
- No `AGENTS.md` existed previously; a minimal one was added with the Knowledge wiki section.

Last updated: 2027-01-01 | Sources: index.html, legal.html, main.js, styles.css, CNAME, .nojekyll, README.md
