# Content, placeholders and gaps

The site is an early-stage business site: structure and brand are settled, but a number of user-visible strings are explicitly placeholders and should not be mistaken for final copy.

## Known placeholders

- **Contact**: `#contact` form posts via `mailto:hello@wibble.works`; the note says "This opens your email client addressed to hello@wibble.works. Prefer to talk? Booking link placeholder." There is no booking integration.
- **Legal**: `legal.html` shows "Last updated: placeholder date", "Business address placeholder", "Retention — placeholder", "analytics placeholder", "ICO placeholder link", and placeholder terms/booking/IP clauses. The privacy notice names Chris Edwards trading as Wibble.Works as data controller.
- **Footer**: "Address placeholder" alongside `hello@wibble.works`.
- **Product copy**: TeamAgent is "Contact for details"; Flowport is "In development, dev preview live" pointing at `https://dev.flowport.co.uk`.

## ⚠️ CONFLICT: cookie storage wording

`legal.html` Cookie Policy says only the "cookie-consent choice storage" is used and "analytics (optional) — only with consent placeholder", but `main.js` actually stores consent in `localStorage` (`wibble-cookie-consent-v1`) and no analytics script is loaded at all. Either the policy should say local storage, or the implementation should move to a cookie; analytics remains unimplemented.

## Other observations

- `README.md` is a one-line title (no setup/docs); the wiki now supplements it.
- The site has no `AGENTS.md` before this bootstrap, no CI workflow, no tests, and no build tooling — deployment is direct from the repo (see [Static hosting and tooling](../tools/static-hosting-and-tooling.md)).
- `#about` and `#contact` reuse the `.section` background rhythm (banded vs plain); both `#training` card count and `#consultancy` card count changed over time via merges (PRs #1/#2), so copy is the main moving part.
- Accessibility intent (skip links, `aria-*`, focus styles) is present in markup/styles, but there is no automated check in-repo.

Last updated: 2027-01-01 | Sources: index.html, legal.html, main.js, README.md, git log
