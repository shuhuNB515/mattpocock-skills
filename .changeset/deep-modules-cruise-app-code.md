---
"mattpocock-skills": patch
---

`setup-ts-deep-modules`: `lint:boundaries` now cruises the whole source tree instead of only the packages folder, so a deep import from app code fails with `entrypoint-boundary-from-app` instead of passing silently. The proof step now checks that failure too.
