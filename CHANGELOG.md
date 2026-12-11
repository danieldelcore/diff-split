# diff-split

## 0.2.0

### Minor Changes

- 9486b39: Add initial `diff-split` CLI for splitting staged monorepo diffs into independent PR branches.

  - Implements portable git-only split workflow (no hosted API dependency)
  - Adds extensible split strategies: `by-package`, `groups-of-n`, and `by-owner`
  - Adds safety/replay state via `.diff-split` snapshots and run manifests
  - Includes dry-run mode, optional hook verification flag, vitest tests, and oxlint setup

### Patch Changes

- 9c8ce35: Build and validate the CLI before publishing, and automate npm releases from main with Changesets and trusted publishing.
