# SlopLock Demo

This is a minimal public demo of the [SlopLock GitHub Action](https://github.com/marketplace/actions/sloplock).

The `main` branch is intentionally clean. The demo pull request adds a dependency name that does not exist in the public npm registry, so SlopLock blocks it before merge.

## What To Look For

- The workflow uses `theinfosecguy/sloplock@v1`.
- `actions/checkout` uses `fetch-depth: 0` so changed-only scans can compare against the pull request base.
- The job runs with `contents: read` and `pull-requests: write`, which lets SlopLock write annotations, a step summary, and one sticky pull request comment.

## Add The Same Gate

Create `.github/workflows/sloplock.yml`:

```yaml
name: SlopLock

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  sloplock:
    name: SlopLock dependency gate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: theinfosecguy/sloplock@v1
```
