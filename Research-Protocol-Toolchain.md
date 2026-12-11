# Research: protocol dependency and fuzz toolchain

*Status:* Complete · *Date:* 2026-12-11 · *Spike:* [#7](https://github.com/OpenHATOS/otakrs/issues/7) · *Tracker:* [#21](https://github.com/OpenHATOS/otakrs/issues/21)

## Result

A throwaway prototype in `/tmp/otak-toolchain-spike` builds `quick-xml`, `time`, `prost`, `prost-build` and `protox` on Rust 1.85, generates protobuf code without system `protoc`, passes the default-feature Wasm check, and runs a bounded `cargo-fuzz` target.

The important constraints are version pins, not API surprises:

| Crate | Version | Constraint |
|---|---|---|
| `quick-xml` | 0.38.3 | 0.42.0 requires Rust 1.86. Pin 0.38.x for the 1.85 MSRV. |
| `time` | 0.3.44 | 0.3.55 requires Rust 1.88. Pin 0.3.44. |
| `prost` | 0.14.6 | MSRV 1.85. |
| `prost-build` | 0.14.6 | Build dependency. |
| `protox` | 0.10.0 | MSRV 1.85; pure-Rust compiler. |
| `bytes` | 1.12.2 | Transitively used by prost. |
| `tokio-util` | 0.7.20 (optional `codec`) | Pulls tokio 1.54.1; default features stay tokio-free. |

The workspace should pin `quick-xml` and `time` at these versions (or raise the MSRV in an ADR). A `cargo add` of the latest versions fails the 1.85 check.

## Evidence

**No system protoc.** The build script uses `protox::compile(["proto/spike.proto"], ["proto"])` and `prost_build::Config::compile_fds(fd)`. Building with `PROTOC=/nonexistent/protoc cargo build` succeeds, so no `protoc` binary is invoked.

**MSRV.** `cargo +1.85.0 check` and `cargo +1.85.0 test` pass with the pinned graph.

**Wasm.** `cargo check --target wasm32-unknown-unknown` and `--no-default-features` pass. `--features codec` also compiles for wasm in this prototype, but the codec feature is not required for the default-feature contract.

**Tests.** Three tests pass:

- `xml_time_roundtrip`: `quick-xml` attributes plus `time` RFC 3339 parsing of `2026-12-11T21:00:00.000Z` to `1797022800000` ms.
- `proto_roundtrip`: a `TakMessage` with a `CotEvent` encodes and decodes; 40 bytes.
- `control_roundtrip`: a `Control` oneof round-trips.

**Fuzz.** `cargo-fuzz` 0.13.2 on nightly, target `decode`:

```sh
cargo +nightly fuzz run --target x86_64-unknown-linux-gnu decode -- -runs=1000 -max_len=1024
```

Result: 1,000 runs, 47 corpus entries, `cov: 152`, no crashes. The default `cargo-fuzz` invocation selected `x86_64-unknown-linux-musl` and failed with `sanitizer is incompatible with statically linked libc`; pass the GNU target explicitly in this environment.

## Prototype shape

```text
Cargo.toml        edition 2024, rust-version 1.85, optional codec feature
build.rs          protox::compile -> prost_build::Config::compile_fds
proto/spike.proto TakMessage oneof { CotEvent, Control }
src/lib.rs        quick-xml + time parse, prost encode/decode, 3 tests
fuzz/             libfuzzer target `decode`
```

The prototype is not committed. It is evidence for [#39](https://github.com/OpenHATOS/otakrs/issues/39) and [#44](https://github.com/OpenHATOS/otakrs/issues/44), which own the real model and `.proto` build.

## Risks

- Dependency drift can silently raise the MSRV. Add `quick-xml = "=0.38.3"` and `time = "=0.3.44"` (or a compatible range) and keep `just msrv` in CI.
- `cargo-fuzz` needs a host GNU target in this environment; the CI fuzz job in [#57](https://github.com/OpenHATOS/otakrs/issues/57) must set it explicitly.
- The 1,000-run smoke is not coverage evidence for the real parser. The M0 fuzz task owns longer bounded runs and corpus management.
- `protox` must stay a build dependency; a host `protoc` is not part of the toolchain contract.

## Reproduction

```sh
cargo new --lib /tmp/otak-toolchain-spike
cd /tmp/otak-toolchain-spike
# Pin the versions from the table, add the proto, build.rs and lib.rs above.
PROTOC=/nonexistent/protoc cargo build
cargo +1.85.0 test
cargo check --target wasm32-unknown-unknown
cargo fuzz init
cargo +nightly fuzz run --target x86_64-unknown-linux-gnu decode -- -runs=1000 -max_len=1024
```
