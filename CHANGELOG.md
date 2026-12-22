# Changelog

## 0.1.0

Initial release.

- Read-only vault linter for Muninn Markdown vaults, built on `wikilink`.
- Reports broken wikilinks, missing heading and block fragments, duplicate titles, and skipped
  unreadable/non-UTF-8 files.
- Deterministic human and JSON output with 1-based line numbers.
- `--list-links` mode compatible with `muninn --list-links`.
- `--no-fragments` mode for link/title checks only.
- Exit codes: 0 clean, 1 lint problems, 2 usage/read error.
- Unit tests, in-memory vault fixtures, and `verify.property` shrinking property tests.
