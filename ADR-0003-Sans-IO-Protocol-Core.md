# ADR-0003: Keep framing and negotiation sans-IO

*Status:* Accepted · *Date:* 2026-12-11

## Context
The same protocol logic runs over tokio TCP/TLS, UDP multicast, the browser WebSocket and tests.

## Decision
`otak-proto` exposes push and pull decoders and state machines with no I/O and no clock (the caller passes in `now`). A tokio-util codec is an optional `codec` feature.

## Consequences
+ wasm-compatible, deterministic tests, one implementation.
- Callers write a thin driver loop.
