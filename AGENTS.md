# Agent Guide

Raycast extension for put.io files, transfers, and history, installed from the
[Raycast Store](https://www.raycast.com/putio/putio). Commands, preferences,
and scripts live in the [extension manifest](./package.json); source lives in
`src/`. Contributor setup and validation live in
[CONTRIBUTING.md](./CONTRIBUTING.md).

## Verification

- When behavior changes, smoke test the affected command with `pnpm run dev`.
  It uses the app-specific password from your local Raycast preferences, so
  Delete, Rename, and Add Transfers act on that real put.io account.
- Docs-only changes need no runtime proof. `pnpm run markdown:check` checks
  formatting. Confirm external links and commands yourself.
