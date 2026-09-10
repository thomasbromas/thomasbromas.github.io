# What this repo published, and what came off

## 2026-09-09 — the health pages came off the public host

`health-dashboard/index.html`, `relationships/zach/index.html` and `relationships/chase/index.html` were live on `duttonbrown.github.io/tb-pages`, unauthenticated. Between them they carried a full name, a date of birth, a sex, an age and a 99-biomarker Quest Diagnostics panel for two people who are not Thomas. Nothing linked them from `index.html` except the Health section, but an unlinked page on a public host is still a public page — search engines find it, and the repo itself is world-readable on GitHub.

They were deleted along with the Health section of the landing page, which had one other card: a dimmed placeholder for Thomas's own report that announced a test result was coming.

The generators stayed in `thomas`, and were changed in the same pass so they cannot repeat this: `projects/health-dashboard/tb_pages_gate.py` refuses to write into this repo unless `TB_PAGES_GATE_PASSWORD` is set, and then writes only the encrypted lock page, reusing `projects/gag-files/encrypt.mjs` rather than copying it. The pages can go back up whenever Thomas wants them gated.

The repo rule that came out of it is the first bullet in `CLAUDE.md`: no personal data of anyone but Thomas, ever, in any file here.

## 2026-09-09 — the live URL was wrong in three places

`CLAUDE.md`, `README.md` and `thomas/projects/personal-brand/README.md` all named `thomasbrown-personal.github.io/tb-pages`. The git remote is `github.com/duttonbrown/tb-pages`, so the host is `duttonbrown.github.io` — which `index.html`'s own footer and the gag-files README had right the whole time. All three now say `https://duttonbrown.github.io/tb-pages/`. The remote is correct; it was the docs that were wrong.
