# Brand, palette and design rules

Brand styling is defined once in `:root` tokens at the top of `styles.css` ("Direction C: violet-led") and consumed by `index.html`, `legal.html` and `styles.css` itself. No CSS framework, preprocessor or build step is used.

## Tokens

| Token | Value | Intent |
|---|---|---|
| `--brand-violet` | `#8b53ff` | Hero background, card dots, focus rings |
| `--brand-violet-dark` | `#6f28ff` | Primary buttons, links, kickers — passes AA with white text |
| `--brand-violet-tint` | `#f1e9ff` | Alternating section bands (`#consultancy`, `#about`) |
| `--brand-plum` | `#412234` | Headings, dark surfaces, footer, cookie banner, nav-toggle lines |
| `--brand-amber` | `#ffa62b` | Energy accents only (hero CTA, footer link hover, cookie links) |
| `--brand-brick` | `#bb342f` | Errors only (reserved; not currently used in markup) |
| `--bg` / `--card` / `--line` | `#fefcfb` / `#ffffff` / `#e5e7eb` | Page background, cards, borders |
| `--text` / `--text-body` / `--text-faint` | `#412234` / `#5a4453` / `#8a7584` | Heading, body, meta text |
| `--on-dark` / `--on-dark-sub` | `#ffffff` / `#e9ddf5` | Text on violet/plum |

Type: `--font-display: "Comfortaa", "Trebuchet MS", system-ui, sans-serif` for headings and brand word; `--font-body: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif` for body. Both loaded from Google Fonts in the page `<head>` with preconnect. `--radius: 12px`; `--wrap: 1200px` (`.wrap.narrow` = 820px).

## Component rules

- Buttons `.btn` + variants: `.btn-primary` (violet-dark, white text), `.btn-plum`, `.btn-amber` (plum text), `.btn-ghost` for dark surfaces, `.btn-small`.
- Cards: `.card` on white with `--line` border and 12px radius; grids `.cards-3` and `.cards-2` collapse to one column under 900px.
- Sticky header is `--bg` with bottom border; mobile nav replaces links below 760px.
- Accessibility baseline: skip link, `lang="en-GB"`, visible `:focus` outlines on form fields, semantic sections with `aria-labelledby`, decorative images `alt=""` / `aria-hidden`. There are no docs or tests beyond the markup itself.
- The palette is also documented in `Wibble Pallette.pdf` and `artwork/`, while `assets/` holds the web-ready favicon (64px), badge (256px) and white lockup (640/1024px).

## ⚠️ CONFLICT

`legal.html` Cookie Policy says the consent choice is stored using "cookie-consent choice storage", but `main.js` uses `localStorage` key `wibble-cookie-consent-v1`, not a cookie. See [Content, placeholders and gaps](content-and-gaps.md).

Last updated: 2027-01-01 | Sources: styles.css, index.html, legal.html, main.js, Wibble Pallette.pdf, assets/, artwork/
