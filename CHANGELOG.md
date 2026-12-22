# Changelog

## 0.1.1

- Existing attachment and board embeds (`![[pic.png]]`, `![[doc.pdf]]`, `![[Plan.excalidraw]]`) now resolve with Muninn’s attachment-path rules (note folder, vault root, every visible folder by relative or bare filename) and are no longer reported as broken wikilinks.
- Rejects absolute and dot-segment (`..`) target paths and only accepts existing regular files.
- Added regression coverage (15 tests total).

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
