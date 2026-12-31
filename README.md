# muninn-vault-lint

[![BloodPkg](https://bloodpkg.org/badge/raythurman2386/muninn-vault-lint.svg)](https://bloodpkg.org/pkg/raythurman2386/muninn-vault-lint/)

A real, read-only linter and link indexer for a [Muninn](https://github.com/raythurman2386/muninn)
Markdown vault, written in pure [Blood](https://github.com/anomalyco/blood) 0.0.28.

It uses the [`wikilink`](https://github.com/raythurman2386/blood-wikilink) package for
Obsidian-style wikilink parsing and mirrors Muninn's vault resolution rules.

## What it checks

- **Broken wikilinks** — unresolved `[[target]]`, `[[folder/Note]]`, `[[Note|alias]]`, etc., with
  1-based source line numbers.
- **Broken fragments** — `[[Note#Heading]]` headings not found in the target note, and
  `[[Note#^block]]` block references not found in the target note. Self links like
  `[[#Heading]]` are checked against the current note.
- **Duplicate titles** — notes sharing a case-insensitive file-stem title, with the deterministic
  path order Muninn uses for resolution.
- **Skipped files** — unreadable or non-UTF-8 Markdown files are counted, not silently dropped.
- **Attachments and boards** — existing non-Markdown targets (`![[pic.png]]`, `![[doc.pdf]]`, `![[Plan.excalidraw]]`) resolve through Muninn’s attachment path rules and are not reported as broken links; missing or escaping (`..`) targets still are.
- **Muninn-compatible `--list-links`** — sorted, deduplicated `referrer -> target` lines, with
  `missing:<target>` for unresolved links, matching `muninn --list-links` output byte-for-byte.

Scanning matches Muninn's vault walk: `.md` files with ASCII case-insensitive extension, at most
12 folders deep, skipping dot entries and symlinks, in deterministic path order.

## Prebuilt binary (Linux x86-64)

Download the pinned release asset and verify its checksum:

```sh
ver=0.1.1
curl -fsSLO "https://github.com/raythurman2386/muninn-vault-lint/releases/download/v${ver}/muninn-vault-lint-${ver}-linux-x86_64"
curl -fsSLO "https://github.com/raythurman2386/muninn-vault-lint/releases/download/v${ver}/SHA256SUMS.txt"
sha256sum -c SHA256SUMS.txt
chmod +x "muninn-vault-lint-${ver}-linux-x86_64"
./muninn-vault-lint-0.1.1-linux-x86_64 --help
```

The binary requires Linux x86-64 (x86-64-v3) and glibc 2.34+. macOS arm64 and Windows
binaries are not published yet; build from source below.

## Build

Requires Blood `0.0.28` (Linux x86-64/arm64 or macOS arm64) and Clang 16+.

`package.blood` depends on the published `wikilink` package at tag `v0.1.0`:

```blood
Dep { name: "wikilink", source: .Git { url: "https://github.com/raythurman2386/blood-wikilink.git", tag: "v0.1.0" } }
```

The library is published at https://github.com/raythurman2386/blood-wikilink/tree/v0.1.0:

```sh
git clone https://github.com/raythurman2386/muninn-vault-lint
cd muninn-vault-lint
blood pkg lock          # resolves wikilink v0.1.0 and test-only verify
blood build -o muninn-vault-lint
./muninn-vault-lint --help
```

Run `blood pkg lock` after cloning to refresh `package.lock` (it pins `wikilink` v0.1.0 and
test-only `verify`). If you use a different owner or tag, update `package.blood` first.

### Local development with a `wikilink` checkout

While developing both packages side by side, use a workspace containing both directories, with:

```blood
Workspace { members: ["blood-wikilink", "muninn-vault-lint"] }
```

and change the dependency in the CLI package to `Dep { name: "wikilink" }`. The released
manifest keeps the Git source so consumers do not need the checkout.

## Usage

```sh
muninn-vault-lint <vault>
muninn-vault-lint --json <vault>
muninn-vault-lint --list-links <vault>
muninn-vault-lint --no-fragments <vault>
```

| Flag | Effect |
| --- | --- |
| `<vault>` | Vault root folder (required). Can be placed after `--`. |
| `--list-links` | Print sorted, deduplicated `referrer -> target` lines (same format as `muninn --list-links`). |
| `--json` | Print the lint report as pretty-printed JSON with a trailing newline. Cannot combine with `--list-links`. |
| `--no-fragments` | Skip heading and block-reference validation; broken links and duplicate titles are still reported. |
| `-h`, `--help` | Print usage and exit 0. |
| `-V`, `--version` | Print `muninn-vault-lint 0.1.1` and exit 0. |

Exit codes:

- `0` — clean (no broken links, broken fragments or duplicate titles)
- `1` — lint problems found (or stdout write failed)
- `2` — usage error, unreadable/missing vault root, or `--json`/`--list-links` conflict

### Human output

```text
notes: 18
links: 56
broken links: 2
  Reading List.md:5 -> The Design of Everyday Things
  Reading List.md:6 -> Thinking in Systems
broken fragments: 0
duplicates: 0
skipped: 0
```

With fragments:

```text
broken fragments: 1
  Note.md:3 -> Target.md#Missing (heading)
  Note.md:7 -> Target.md#^gone (block)
```

With duplicates:

```text
duplicates: 1
  Welcome (2 notes: a/Welcome.md, b/Welcome.md)
```

### JSON output

`--json` emits a stable object derived from `Report`:

```json
{
  "notes": 6,
  "links": 14,
  "broken_links": [
    {
      "from": "Home.md",
      "target": "Missing",
      "line": 2
    }
  ],
  "broken_fragments": [],
  "duplicates": [
    {
      "title": "Dup",
      "notes": ["other/Dup.md", "sub/Dup.md"]
    }
  ],
  "skipped": 1,
  "ok": false
}
```

Vectors are sorted deterministically and contain unique diagnostics:

- `broken_links` sorted by source path (case-insensitive then exact), line, target; unique by
  `(from, target)` with the first occurrence's line.
- `broken_fragments` sorted by source path, target path, kind (`heading`/`block`), fragment, line;
  unique by `(from, target, kind, fragment)`.
- `duplicates` sorted by title; `notes` are in vault path order.

## Rules and parity notes

- **Parsing** is delegated to `wikilink.parse_links`: fenced code blocks, inline code spans and
  backslash escapes are skipped; alias/heading/self-link forms are handled there.
- **Target resolution** mirrors Muninn's `Vault::resolve`:
  1. Trim; replace `\` with `/`; drop a `#fragment`; strip leading `./` and `/`; strip trailing
     `/` while longer than one byte; strip one trailing `.md` (ASCII case-insensitive); trim.
  2. Empty target (self link) resolves to the note itself.
  3. Targets containing `/` match the full vault-relative path stem case-insensitively, with a
     unique suffix match (longest tail) fallback; **no** bare-title fallback for path-qualified
     targets.
  4. Bare targets match the case-insensitive file-stem title. Duplicate titles resolve to the
     note with the lexicographically smallest vault-relative path.
- **Case folding** uses Blood's `std.text.lower` (simple case mapping), matching ASCII titles and
  paths; unusual multi-scalar Unicode titles may differ from Rust's full `to_lowercase`, just as
  in other Blood packages.
- **Fragment matching** uses `wikilink.heading_offset` (ASCII case-insensitive ATX heading
  match, outside fences) and `wikilink.block_offset` (`^id` trailing/standalone block anchors,
  outside fences).
- **Duplicate titles** compare case-insensitive file stems, matching Muninn's duplicate-title
  check.
- **Missing vault root** is an exit-2 error here; Muninn's UI vault loader creates a missing vault,
  while a linter should require an existing folder.
- **Symlinks** are skipped because only `File` and `Dir` directory entries are traversed.
- This tool never writes to the vault, never opens sockets, and has no runtime capability beyond
  `std.sys.Fs`, `std.sys.Env` and `std.sys.Stdio`.

## Library API

The package exposes a small library for other Blood tools:

```blood
namespace muninn_vault_lint

pub struct Options { pub check_fragments: bool = true }
pub struct Report { … }
pub struct BrokenLink { … }
pub struct BrokenFragment { … }
pub struct DuplicateTitle { … }

pub fn lint_vault(root: str, opts: Options) -> Report needs { std.sys.Fs } fails { std.sys.IoError }
pub fn list_links(root: str) -> Vec<str> needs { std.sys.Fs } fails { std.sys.IoError }
pub fn normalise_target(target: str) -> str
pub fn line_of(source: str, offset: u64) -> u64
```

## Testing

From the package directory (with dependencies fetched):

```sh
blood check
blood test .
blood lint muninn-vault-lint   # package-only findings
```

The suite has 15 tests:

- `vault_tests.blood` — target normalisation, line counting, in-memory `MemFs` vault fixture
  covering broken links/fragments/duplicates/skipped files, attachment/board resolution, `--no-fragments`,
  clean vault, hidden-folder and depth-12 scan rules, `--list-links`, deterministic human output,
  JSON round-trip.
- `cli_tests.blood` — argument parsing (`--json`, `--no-fragments`, `--list-links`, `--`, unknown
  option, extra path), usage text and version.
- `property_tests.blood` — `verify.property` shrinking properties for `normalise_target`
  invariants and monotonic `line_of` bounds on generated UTF-8 text.

## License

MIT. See [LICENSE](LICENSE).
