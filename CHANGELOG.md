# renovate-config

## 0.4.0

### Minor Changes

- dddf0e6: Limit lock file maintenance to the first four hours of Saturday, UTC, instead of the whole day. Renovate opens a fresh pull request on every run inside the window, and the hosted app runs every four hours, so a whole day made far more than one per repository.

## 0.3.0

### Minor Changes

- 0730e23: Let lock file maintenance pass the release-age check without a release timestamp, which it doesn't have. Its pull requests no longer stay pending on `renovate/stability-days`.

## 0.2.0

### Minor Changes

- cd5e3d4: Rebase Renovate pull requests only when they conflict, instead of every time the default branch moves. Release tag bumps of `langri-sha/skills`, which merge themselves, still rebase whenever they fall behind.

## 0.1.1

### Patch Changes

- 2e50548: Hold TypeScript below 7.

## 0.1.0

### Minor Changes

- f5e4e7c: Version the preset with Changesets.
