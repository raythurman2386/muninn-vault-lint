# muninn-vault-lint

This is a standalone Blood application package (`package.blood` + `.blood` files).

- The CLI entry point is `muninn_vault_lint.main`; library functions live in `vault.blood` and
  argument parsing/rendering in `main.blood`.
- The runtime dependency is the published `wikilink` package at Git tag `v0.1.0`
  (`github:raythurman2386/blood-wikilink`; for local side-by-side development, use a workspace and a
  workspace member dependency). `verify` is a `.Blood` test-only dependency.
- Run `blood check` and `blood test .` after edits (both auto-sync disk); run `blood lint
  muninn-vault-lint` for package-only lint findings.
- `blood guide` covers syntax/rules; `blood guide std` lists stdlib signatures.
- The CLI is read-only over the vault and uses only `std.sys.Fs`, `std.sys.Env`, `std.sys.Stdio`.
- `package.lock` pins `wikilink` v0.1.0; refresh it with `blood pkg lock` after dependency updates.
