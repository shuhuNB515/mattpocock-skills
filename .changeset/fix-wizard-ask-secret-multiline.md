---
"mattpocock-skills": patch
---

`wizard`'s `ask_secret` now reads a secret until an empty line, so a pasted multi-line secret (PEM key, service-account JSON) is captured whole instead of only its first line spilling the rest into the next prompt. `ask` and `ask_secret` also preserve leading and trailing whitespace.
