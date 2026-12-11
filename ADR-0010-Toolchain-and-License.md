# ADR-0010: Edition 2024, MSRV 1.85, MIT

*Status:* Accepted · *Date:* 2026-12-11

## Context
The repo is MIT. We need modern language features.

## Decision
The workspace inherits Rust Edition 2024, `rust-version = "1.85"` and `license = "MIT"`. The development toolchain is pinned separately in `rust-toolchain.toml`. CI tests the locked workspace with Rust 1.85.0. This verifies the scaffold today and will test the actual dependency graph as code lands. Use compatible dependency releases or record an explicit MSRV change in an ADR.

`cargo-deny` allow-lists MIT, Apache-2.0, BSD-2/3, ISC, Unicode-3.0 and Zlib. The Bessemer dual-license rule has an explicit MIT policy exception.

## Consequences
+ Permissive downstream use.
- Copyleft dependencies (for example some 2525 symbol sets) are excluded.
