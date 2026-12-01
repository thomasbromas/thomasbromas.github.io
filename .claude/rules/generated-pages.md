---
paths:
  - "gag/**"
---

# Generated pages — edit the generator, not the output

`gag/index.html` is build output. A hand edit here is lost on the next run, and the payload is encrypted, so an edit cannot be merged back into the source either.

- Source and rebuild steps: `~/repos/thomas/projects/gag-files/` (`build.py`, `template.html`, `encrypt.mjs`, `verify.mjs`; the README has the full workflow).
- Rebuild: `node encrypt.mjs '<password>' preview/index.html ~/repos/tb-pages/gag/index.html`, then `node verify.mjs '<password>' ~/repos/tb-pages/gag/index.html` before committing. GitHub Pages deploys on push, about a minute.
- The password is shared out of band and is never committed, to this repo or to `thomas`.
- The same gate covers every other generator that writes here: `~/thomas-repos/thomas-hq/areas/health/projects/function-health-dashboard/tb_pages_gate.py` refuses to write unless `TB_PAGES_GATE_PASSWORD` is set, and then writes only the encrypted lock page. The health dashboard and the two biomarker reports are off the public host until they go back gated; the story is in `docs/archive/public-pages.md`.
