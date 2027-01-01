---
"mattpocock-skills": patch
---

`check-frontmatter` now requires the closing `---` to be the whole line, so files closing with `----` or `---junk` fail the check instead of passing with a block an installer would not parse.
