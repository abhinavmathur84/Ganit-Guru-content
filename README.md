# Ganit Guru content

Public curriculum content for the Ganit Guru iOS app (original material; no copied textbook text).

- `curriculum/classN/unitNN/<concept>.json`: one file per concept, same schema as the app's bundled content.
- `manifest.json` (added by the publish script) lists every file with its SHA-256. The app only uses content whose manifest signature and hashes verify, and that passes the app's safety validators.
- Served over GitHub Pages. Content is data only, never code.

Change content through a pull request, then run the publish script. Do not hand-edit published files.
