# Eduardo Mazieri — Portfolio

Personal portfolio site and CV for Eduardo Mazieri, Senior Product Designer.
Single-file site (`index.html`, inline CSS/JS, no build step) plus
`CV-eduardo-mazieri.pdf` (source: `CV-eduardo-mazieri.html`).

## Preview

Open `index.html` directly in a browser, or serve the folder statically,
e.g. in PowerShell:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure

- `index.html` — the whole site: Approach, Selected work (TAG Design System
  case), Experience, About, plus an accessible image viewer.
- `img/` — TAG imagery shown on the site (`-full` versions open in the viewer),
  plus `og.jpg`, the 1200x630 social-preview image.
- `CV-eduardo-mazieri.pdf` — CV, printed from `CV-eduardo-mazieri.html`.
  Content matches this site; to edit the CV, change the HTML and re-print
  to PDF — don't edit the PDF directly.

## Job search (Notion is the source of truth)

Tracker and interview prep live in Notion, not in this repo. Workflow per role:

1. Check the role against “Job details I look for” before adding it:
   remote-only/-first, €90k+ total, at least 2 other designers, senior/lead
   level matching this portfolio, established company (4+ years),
   well-funded or profitable.
2. Add one row to **Job Applications** (in the Job Search Tracker page):
   `Company / Role`, `Job posting` URL, `Applied on`, `Status`
   (Interested → Interviewing → Offer / Rejected / Ghosted),
   `Next interview`, `Notes`.
3. Put longer prep inside the entry page, drawn from Interview Notes:
   tailored examples, likely questions, and your questions for them.

Notion references:

- Interview Notes: https://app.notion.com/p/3fa3c2e241c58062990bd4bae7e73f9a
- Notes on interview notes (feedback):
  https://app.notion.com/p/40f3c2e241c581dab568c2d966a6c75c
- Job Search Tracker (page holding the database):
  https://app.notion.com/p/a26d4d6908664ddb8edebfabde5f821b
- Job Applications (database):
  https://app.notion.com/p/2335c64106b1452496d81b480f478fe5
- Job details I look for:
  https://app.notion.com/p/40d3c2e241c58060b214ffd8626c386f

Interview prep guidance carried over from “notes on interview notes”:
foreground judgement, leadership and impact over tools; keep AI claims
specific (“I used X, checked it against Y, it helped Z”); keep one
hands-on product-decision example ready; separate scale, adoption and
impact; aim for roughly two minutes per story.

## AI experience on this site

The public AI content (Approach principle + “AI-enabled documentation” in
the TAG case) is distilled from Interview Notes `#AI`: discovery and
benchmarking, design linting against checklist.design/WCAG/DS guidelines,
and documentation drafting measured ~40% faster (3 modules, manual vs
AI-assisted). Interview-only material (e.g. failures) stays in Notion.

## Open items

- The LinkedIn profile itself still says 70+ countries and “handout” where
  the site and CV say 60+ and “handoff” (60+ confirmed correct). Fix the
  wording on LinkedIn for consistency; don't re-export over
  `CV-eduardo-mazieri.pdf` without checking the layout.
- Hosting decided: GitHub Pages on `eduardomazieri.me`. Remaining: create
  the GitHub repo, push, enable Pages with the custom domain, and point
  DNS at GitHub.
