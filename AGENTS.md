# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static, single-page HTML portfolio site**. The only tracked
file is `index.html` (French-language personal portfolio). There is no package
manager, no build step, and no automated tests.

### Serving the site (dev)

Serve the static file with any local HTTP server, then open it in a browser:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
# open http://localhost:8000/
```

(`python3` and `node` are preinstalled, so no dependency installation is needed.)

### Notes / gotchas

- `index.html` references assets that are **not present in the repo** (`Style.css`,
  `armoiries.png`, `uac.jpg`, `regis.jpg`) and sub-pages (`skills.html`,
  `projects.html`, `education.html`, `contact.html`). These resolve to 404s, so the
  page renders with broken images, minimal styling, and dead nav links. This is the
  expected current state — the text content still renders correctly.
- There is nothing to lint, test, or build. "Running the app" means serving the
  static file and viewing it in a browser.
