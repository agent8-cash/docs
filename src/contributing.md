# Contributing

Contributions are welcome — `ethpayserver`, `payserver-client`, and `payserver-commons` are all
MIT-licensed and open to pull requests.

## Before you start

Each repository's own `CLAUDE.md`/`AGENTS.md` is the authoritative contribution guide — read it
first, it covers things that aren't obvious from the code alone:

- [`ethpayserver/CLAUDE.md`](https://github.com/agent8-cash/ethpayserver/blob/testnet/CLAUDE.md) —
  the CI gate, sensitive paths, and conventions that have caused real bugs here before.
- Equivalent files in [`payserver-client`](https://github.com/agent8-cash/payserver-client) and
  [`payserver-commons`](https://github.com/agent8-cash/payserver-commons).

A few things worth knowing up front:

- **These repos are public.** No secrets, internal hostnames, or ticket-tracker links belong in
  source, comments, or commit messages. Describe *why* code exists, not where someone explained
  it internally.
- **Sensitive paths are human-reviewed without exception** — auth, crypto, wallet/key
  derivation, migrations, and anything touching movement of funds. A PR touching these is
  expected and welcome; it just won't be self-merged.
- **`payserver-commons` is pinned by git revision**, not by published version, in the workspace
  `Cargo.toml` of the repos that depend on it. A change there doesn't reach them until that pin
  is deliberately bumped.

## This documentation site

This book lives in its own repository, [`agent8-cash/docs`](https://github.com/agent8-cash/docs),
separate from the code it documents — the same reasoning as the client repo: documentation
should be able to move on its own schedule, and a typo fix here shouldn't need to go through
`ethpayserver`'s own CI gate.

Built with [mdBook](https://rust-lang.github.io/mdBook/); the API reference page renders the
server's OpenAPI spec via [Scalar](https://github.com/scalar/scalar). To build locally:

```bash
cargo install mdbook
mdbook serve
```
