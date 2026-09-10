---
paths:
  - "swiftbladefelix/**"
---

# swiftbladefelix — the zip is part of the deliverable

`swiftbladefelix/swiftbladefelix-site.zip` is not build residue: `index.html` links it as the customer download, and the site's own guide tells Felix to unzip it and edit those files. Rezip the folder after any edit under `swiftbladefelix/` or the download ships a stale site while the live page shows the new one.

- This folder is the master copy. `db-dev/tools/swiftbladefelix-site/` is an older, smaller copy — read from here, and do not sync changes back the other way.
- `README.txt` lists seven files in the folder; nine non-zip files are tracked (`felix-profile.jpg` and `swords-icon.png` are not referenced by `index.html` or `style.css`). Check what the zip actually contains before rebuilding it.
- This is one of the two hand-written areas in the repo — no generator writes here.
