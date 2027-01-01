---
"mattpocock-skills": patch
---

`triage`'s verify step now treats external PR contents and reporter repro steps as untrusted: read them first, list the commands for the maintainer's OK, and run them in a disposable environment, not the maintainer's shell.
