---
"mattpocock-skills": patch
---

`setup-matt-pocock-skills`' GitLab template now uses `glab mr list --output json` (and `glab issue list --output json`), not `-O json`: on `mr list`, `-O` is the deprecated `--opened` flag, so the command errors.
