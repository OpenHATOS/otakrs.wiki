# ADR-0004: Use rustls for all TLS; never OpenSSL

*Status:* Accepted · *Date:* 2026-12-11

## Context
We need static musl binaries, small containers, Flatpak builds and wasm-adjacent crates.

## Decision
Use `rustls` + `tokio-rustls` (aws-lc-rs provider) and `rustls-pemfile`. Handle PKCS#12 with `p12-keystore`. Generate CSRs and certs with `rcgen`.

## Consequences
+ Static builds and memory safety.
- Legacy cipher suites and PKCS#12 encryption (RC2/3DES from old TAK packages) need explicit handling or rejection. Tested against real TAK packages in M2.
