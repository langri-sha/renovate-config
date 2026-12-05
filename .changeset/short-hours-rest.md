---
'renovate-config': minor
---

Limit lock file maintenance to the first four hours of Saturday, UTC, instead of the whole day. Renovate opens a fresh pull request on every run inside the window, and the hosted app runs every four hours, so a whole day made far more than one per repository.
