# ADR-0010: Edition 2024, MSRV 1.85, MIT

*Status:* Accepted · *Date:* 2026-12-11

## Context
The repo is MIT. We need modern language features.

## Decision
All crates use edition 2024, `rust-version = "1.85"` and `license = "MIT"`. `cargo-deny` allow-lists MIT, Apache-2.0, BSD-2/3, ISC, Unicode-3.0 and Zlib.

## Consequences
+ Permissive downstream use.
- Copyleft dependencies (for example some 2525 symbol sets) are excluded.
