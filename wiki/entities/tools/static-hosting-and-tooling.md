# Static hosting and tooling

## Hosting and domain

The site is deployed as plain static files via **GitHub Pages** with a custom domain:

- `CNAME` contains `wibble.works`, so GitHub Pages serves the site at that apex domain.
- `.nojekyll` disables Jekyll processing, so files/folders are published verbatim (important for static assets and any underscore paths).
- There is no build command, package manager, CI workflow or dependency manifest. Editing `index.html`, `legal.html`, `styles.css` or `main.js` and committing to the default branch is the deploy (merge via PR per Wibble workspace rules).
- Git history shows custom-domain and `.nojekyll` added in commit `e3bfa91` ("Add GitHub Pages custom domain and nojekyll").

## Asset layout

| Path | Purpose |
|---|---|
| `assets/favicon-64.png` | Favicon referenced by both pages |
| `assets/logo-badge-256.png` | Header brand badge (displayed 40×40) |
| `assets/logo-lockup-white-640.png` / `-1024.png` | White lockup used in footer/hero surfaces |
| `artwork/` | Source brand files: EPS/SVG logos, JPG/PNG exports, `Profile.pdf`, palette PDF |
| `Wibble Pallette.pdf` | Root copy of the palette document |
| `styles.css` | All design tokens and layout rules (see [Brand, palette and design](../concepts/brand-and-design.md)) |
| `main.js` | Mobile nav and cookie-consent behaviour |

## Conventions and constraints

- Keep everything relative-path: pages reference `styles.css`, `assets/...` and sub-site folders without leading slashes, which works on both GitHub Pages preview URLs and the custom domain.
- No server-side code, cookies set by the server, or analytics scripts exist; the contact form relies on the visitor's mail client (`mailto:`).
- `.gitignore` excludes `.DS_Store` and `.playwright-mcp/` only.
- If a course repo or redirect folder changes, update the corresponding `*/index.html` canonical/redirect target and card link together — see [Training course sub-sites](../concepts/training-subsites.md).
- Because there is no tooling, validation is manual: check HTML by opening locally, verify links and redirects, and keep the palette tokens consistent.

Last updated: 2027-01-01 | Sources: CNAME, .nojekyll, README.md, styles.css, main.js, index.html, legal.html, assets/, artwork/, .gitignore, git log
