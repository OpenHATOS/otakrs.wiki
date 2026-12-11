# ADR-0002: Write our own `.proto` files and generate them with prost + protox

*Status:* Accepted · *Date:* 2026-12-11

## Context
The upstream `.proto` files live in ATAK-CIV source trees that are not MIT-licensed. A system `protoc` complicates Flatpak, rpm and deb builds.

## Decision
We write the `.proto` files by hand from the field table in [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1); field numbers and names are interoperability facts. `build.rs` compiles them with `protox`, a pure-Rust compiler, and generates code with `prost-build`.

## Consequences
+ No GPL vendoring, and builds are hermetic.
- We must keep the files in step with upstream by hand. Golden vectors catch drift.
