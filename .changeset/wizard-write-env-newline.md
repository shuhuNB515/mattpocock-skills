---
"mattpocock-skills": patch
---

`wizard`'s `write_env` now fails without touching `.env` when the value contains a newline, instead of writing an unterminated single-quoted line that breaks dotenv parsing.
