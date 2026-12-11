# Development Guide

## Toolchain
- Rust stable (MSRV 1.85), with targets `wasm32-unknown-unknown` and `x86_64-unknown-linux-musl`. `rust-toolchain.toml` pins them.
- Optional tools: `cargo-deny`, `cargo-fuzz` (nightly), `wasm-pack`, `cargo-dist`, `cargo-deb`, `cargo-generate-rpm`, `flatpak-builder`, `docker buildx`, `helm`.
- `protoc` is **not** needed ([ADR-0002](ADR-0002-Own-Proto-Definitions)).

## Everyday commands
```sh
cargo fmt --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo check -p otak-cot -p otak-proto --target wasm32-unknown-unknown
cargo +nightly fuzz run stream_v1 -- -max_total_time=60
npx @redocly/cli lint api/openapi/*.yaml          # OpenAPI specs
npx @asyncapi/cli validate api/asyncapi/tak-streams.yaml
```

## Working method
- Test first. Each plan task lists its failing tests before the code.
- Branch from `main`. Use one PR per plan task, or per tightly coupled pair of tasks. Commit messages follow Conventional Commits (`feat(proto): …`).
- A protocol change starts with a captured golden vector in `testdata/`, and then gets a test.
- Changes to the wire format update the matching [Standards](Standards) page in the same PR.
- **tak.gov material** stays in the git-ignored `tak-gov/` folder. Record facts on the wiki (field numbers, paths, behaviours) and never copy files or large excerpts. TAK Server is GPLv3; see [Research-TAK-gov-Artifacts](Research-TAK-gov-Artifacts).

## Where things are documented
| Kind | Location |
|---|---|
| Research, standards, specs, ADRs, RFCs, plans, guides | This wiki |
| Web service contracts (OpenAPI, AsyncAPI) | Repo `api/`. Explained on [Web-Services](Web-Services). Update them in the same PR as the handler. |
| API docs | rustdoc (`cargo doc --open`), published from CI to GitHub Pages |
| User-facing README and install steps | The repo `README.md` |
