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
