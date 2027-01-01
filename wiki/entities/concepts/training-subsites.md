# Training course sub-sites

Each training card in `index.html` links to a local folder containing a tiny HTML redirect page, not a course. The courses themselves live in separate GitHub Pages repositories under the `wibbleworks` GitHub organisation.

## Local redirect folders

| Local path | Redirect target |
|---|---|
| `genai/` | `https://wibbleworks.github.io/GenAI/` |
| `quantum/` | `https://wibbleworks.github.io/Quantum/` |
| `pbac/` | `https://wibbleworks.github.io/PBAC/` |
| `contextengineering/` | `https://wibbleworks.github.io/ContextEngineering/` |
| `systemsthinking/` | `https://wibbleworks.github.io/SystemsThinking/` |

Each `index.html` is identical in shape: `<meta http-equiv="refresh" content="0; url=...">`, a matching `<link rel="canonical">`, a fallback link paragraph, and `location.replace(...)` in a script. They exist so `wibble.works/<course>/` works on the marketing domain and sends visitors to the hosted interactive course. Keeping the folder name and target URL in sync is the only maintenance needed when a course repo is renamed.

## Course catalogue (from `index.html`)

- **Gen AI: Zero to Day One** — beginner, hands-on; generative AI from first principles with working demos.
- **Quantum: Zero to Day One** — beginner, hands-on; quantum computing foundations.
- **Policy Based Access: Zero to Day One** — intermediate; policy-based access models, policies and audit-ready controls (replaced the earlier "Private Cohorts" card).
- **Context Engineering — Technical Field Manual** — intermediate; 30-lesson 101-to-PhD course on designing the system behind the answer.
- **Systems Thinking & Design — Strategy & Design Field Manual** — intermediate; 30 lessons on causal loops, stocks and flows, Wardley Mapping and decision-making.

All cards are marked "Onsite or remote • Hands-on". Git history shows the two field manuals were added most recently (merge of PR #2), and the relative redirect pages were introduced in PR #1.

## Notes

The course sites are outside this repository; this repo only owns the redirect stubs and marketing descriptions. A change to a course title can require editing both the card copy in `index.html` and the redirect folder's `<title>`. Because these are zero-delay redirects, they carry no design tokens from `styles.css` — see [Brand, palette and design rules](brand-and-design.md).

Last updated: 2027-01-01 | Sources: index.html, genai/index.html, quantum/index.html, pbac/index.html, contextengineering/index.html, systemsthinking/index.html, git log
