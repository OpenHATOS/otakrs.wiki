# Development Guide

## Toolchains and setup

Use the exact development toolchain in the repository’s `rust-toolchain.toml`. It includes rustfmt, Clippy and the core Wasm target. The separate MSRV is Rust 1.85.0. Install `just`, nextest, cargo-deny and Node using the [repository setup instructions](https://github.com/OpenHATOS/otakrs/blob/main/CONTRIBUTING.md). M0 code generation uses protox ([ADR-0002](ADR-0002-Own-Proto-Definitions)).

## Everyday commands

| Command | Purpose |
|---|---|
| `just ci` | Run the Rust, MSRV, Wasm, contract and dependency checks used by CI |
| `just rust` | Check format, Clippy, nextest, doctests, rustdoc and default-feature Wasm |
| `just msrv` | Test the locked workspace with Rust 1.85.0 |
| `just api` | Install locked validators and check the OpenAPI and AsyncAPI contracts |
| `just deny` | Check advisories, licenses, bans and sources |
| `just maturity` | Run Bessemer for the current Level 1 target |

The scaffold permits an empty nextest suite with a warning. Remove that allowance when the first protocol tests land. Make Bessemer Level 1 blocking at M0 sign-off once the applicable rules pass. Follow with Level 2 as the supply-chain controls and CI evidence mature.

The M0 plan defines the nightly fuzz targets. Packaging toolchains and install checks arrive with the channels in the [Packaging Guide](Packaging-Guide).

## Working method

- Use focused PRs and Conventional Commits, for example `feat(proto): support stream framing`.
- Pair protocol fixes with a regression test. Keep unit tests beside the implementation and public API integration tests in the owning crate’s `tests/`.
- Put shared fixtures in `testdata/` and label their provenance. Follow the [RFC process](RFC-Process) for changes to normative wire behavior.
- Update the contract in `api/` when changing its HTTP or WebSocket implementation. Link wiki revisions and repository PRs when both describe the same change.
- Keep restricted tak.gov downloads in the ignored `tak-gov/` directory. Use redistributable fixtures and record sources on the wiki. [TAK artifact research](Research-TAK-gov-Artifacts)

## Where things are documented

| Kind | Location |
|---|---|
| Research, standards, architecture, ADRs, RFCs and plans | This wiki |
| Web service contracts | Repository `api/`. See [Web Services](Web-Services). |
| Rust API documentation | Run `just docs`. Publishing to GitHub Pages is planned. |
| Setup and contribution workflow | Repository `README.md`, `CONTRIBUTING.md` and `AGENTS.md` |
