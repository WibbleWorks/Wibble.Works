# Site structure

Wibble.Works is a static, single-page marketing site for Chris Edwards' products, consultancy and training, plus a separate legal page. There is no framework, templating or build step: `index.html`, `legal.html`, `styles.css` and `main.js` are served as written.

## Pages

- **`index.html`** — the whole marketing site, navigated by in-page anchors:
  - header nav `#products`, `#consultancy`, `#training`, `#about`, `#contact` (sticky header, mobile hamburger `#nav-toggle` toggling `.site-nav.open` via `main.js`);
  - **hero** — "Software, advice & training that ship.", CTA buttons to `#products` (plum) and `#consultancy` (amber);
  - **Products** (`#products`, 3 cards): TeamAgent ("Contact for details"), invntri.xyz (live, links to `https://invntri.xyz`), Flowport (in development, links to `https://dev.flowport.co.uk`);
  - **Consultancy** (`#consultancy`, banded section, 5 cards): Data strategy, Solution architecture, Governance process & tooling, Modern lakehouse design, AI readiness & tooling adoption. Positioned for pharma R&D, IT data teams and NHS data leaders, with the engagement method **Review → Blueprint → Sprint**;
  - **Training** (`#training`, 5 cards) linking to per-course redirect folders — see [Training course sub-sites](training-subsites.md);
  - **About** (`#about`) — Chris Edwards' biography;
  - **Contact** (`#contact`) — a `mailto:hello@wibble.works` form (`method="post" enctype="text/plain"`) with name/email/topic/message fields; notes a booking link placeholder;
  - footer with logo lockup, email, anchor nav, legal links, copyright and cookie banner trigger.
- **`legal.html`** — `/legal.html#privacy`, `#cookies`, `#terms` filled with placeholder policy text for a UK data controller.

## Shared chrome

`main.js` (loaded with `defer`) handles mobile nav open/close and cookie consent: it reads/writes `localStorage` key `wibble-cookie-consent-v1`, shows `#cookie-banner` when no choice is stored, and footer links with `id` starting `cookie-settings-link` reopen the banner. The cookie banner is `role="dialog"` with Accept optional / Reject optional buttons. All visible content lives directly in HTML; any copy change is an HTML edit. See [Content, placeholders and gaps](content-and-gaps.md).

Last updated: 2027-01-01 | Sources: index.html, legal.html, main.js
