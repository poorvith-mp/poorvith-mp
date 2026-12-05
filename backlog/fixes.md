# Fixes

Found during the repo-standard pass on 2026-12-05.

## Committed graph cache
`graphify-out/cache/stat-index.json` is committed. It only holds file sizes and timestamps, but it is tool output with no use on a profile page. Delete it and add `graphify-out/` to `.gitignore`.

## Orphan cache entries
The cache lists `.github/workflows/contribution-snake.yml` and `assets/aiscrubber-cover.png`, which are no longer in the repo. Another reason to drop the cache.
