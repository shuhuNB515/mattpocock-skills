---
"mattpocock-skills": patch
---

`diagnosing-bugs`' `hitl-loop.template.sh` now has `capture_multiline`, used for the error-message prompt, so a pasted stack trace is captured in full instead of only its first line spilling the rest into later prompts. `capture` also preserves leading and trailing whitespace.
