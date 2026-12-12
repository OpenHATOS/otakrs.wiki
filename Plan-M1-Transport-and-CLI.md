# Plan: M1 Transport and CLI

*Status:* Transport and CLI implemented; releases and live GUI pending · *Date:* 2026-12-12 · Milestone: [Roadmap](Roadmap)

**Goal:** Add network transport and a `otak` command-line client. It sends and receives CoT over plain TCP, TLS and mutual TLS, and exchanges mesh datagrams. Publish installable CLI artifacts.

**Architecture:** `crates/otak-net` holds the tokio transport: certificate loading, connector/listener setup, and a per-connection loop that drives [`StreamDecoder`], the negotiation state machine and bounded sends. `apps/otak-cli` holds argument parsing and command wiring. `otak-cot` and `otak-proto` stay sans-IO and free of tokio.

**Tech Stack:** Rust 2024 (MSRV 1.85), tokio, tokio-rustls with rustls roots, clap, thiserror, tracing. Tests use tokio in-memory duplex links and the local lab.

## Global Constraints
- `otak-cot`, `otak-proto` keep passing the default-feature Wasm check; no tokio or socket types move into them.
- Wire behavior follows [Standard-Framing](Standard-Framing), [Standard-Stream-Negotiation](Standard-Stream-Negotiation) and the v1 mapping in [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1).
- Ports: 8087 plain TCP CoT stream, 8088 TLS without client authentication, 8089 TLS with client authentication. Document the difference from upstream UDP 8087 and stcp 8088.
- No system certificate stores are modified. Test certificates come from the synthetic lab only.
- Lockfiles are committed; `just ci` and the new CLI checks run from the same recipes.

### Live GUI overlay

`otak-map` now consumes the same stream: mutual TLS, v1 handshake, self marker, per-UID updates, callsigns in the header and stale pruning. Verified against TAK Server 5.9 on Xwayland with synthetic units (see [Interop Testing](Interop-Testing)). Blocked and fixed renderer: issue #174.

### GeoChat

`otak chat` sends broadcast or direct messages and can print relayed chat. `otak-map` selects a live marker, shows its details, receives chat with unread counts and sends to the selected unit or `All`. Verified both directions through TAK Server 5.9 (see [Interop Testing](Interop-Testing)).

### Contacts and groups

The map lists live contacts by `__group` name, marks duplicate callsigns with a UID suffix, shows per-contact unread direct messages and opens a conversation on selection. WinTAK parity for group semantics remains unverified.

## Review Focus
1. **Version switch safety:** never send v1 bytes before the `takp-r` frame is written; keep unread bytes across the switch (already covered in `otak-proto` tests).
2. **Partial reads and writes:** writes are flushed before the decoder advances; reads may return fewer bytes than one frame.
3. **Certificate failures:** a missing, unreadable or wrong client certificate must fail with an actionable error, not a panic.
4. **Shutdown:** Ctrl+C and connection close stop keepalive and exit 0.
5. **Mesh interface selection:** join failures report the interface and address.

---

### Task 1: `otak-net` connection and certificates ✅

**Files:**
- Create: `crates/otak-net/{Cargo.toml,src/{lib.rs,config.rs,tls.rs,client.rs,server.rs,error.rs}}`
- Test: `crates/otak-net/tests/transport.rs`

**Interfaces:**
- `ConnectionConfig { address, tls: Option<TlsConfig> }`, `TlsConfig { server_name, ca: Option<PathBuf>, identity: Option<Identity> }`, `Identity { cert_chain: PathBuf, key: PathBuf }`.
- `pub async fn connect(config: &ConnectionConfig) -> Result<Connection, NetError>`; `Connection` exposes `send(&Event)`, `next(&mut self) -> Option<Payload>`, `set_version`, and `version()`.
- `pub async fn accept(listener: TcpListener, config: &ServerTls) -> Result<Connection, NetError>`.
- `NetError { Io, Tls, Frame, Cot }` with `Display`.
- Keepalive: optional ping every 20 s with a 60 s idle close.

**Tests:** `tokio::io::duplex`-backed connector, split frames across reads, a TLS handshake with the lab CA, and a rejected client certificate.

---

### Task 2: CLI commands ✅

**Files:**
- Create: `apps/otak-cli/{Cargo.toml,src/main.rs}`; add `apps/otak-cli` to the workspace.
- Test: `apps/otak-cli/tests/cli.rs`

**Interfaces:**
- `otak send --to <addr> [--tls --ca <pem> --cert <pem> --key <pem>] --xml <file>|--uid <uid> --type <type> --lat <f64> --lon <f64>`
- `otak listen --bind <addr> [--tls --cert --key --client-ca <pem>]`
- `otak mesh --join <group:port> [--send <file>] [--count <n>]`
- `otak version`
- Exit codes: 0 success, 1 transport or protocol error, 2 usage.

**Tests:** `assert_cmd` against a spawned in-process listener, and a live send to the loopback TAK Server lab recorded on the wiki.

---

### Task 3: Mesh transport ✅ (implemented in `otak mesh`)

**Files:**
- Create: `crates/otak-net/src/mesh.rs`
- Test: in-module

**Interfaces:** `MeshSocket::join(group)`, `send(&Event)`, `recv() -> Payload` using `otak_proto::{mesh_encode, mesh_decode}` and version negotiation by datagram.

---

### Task 4: Installable releases

**Files:**
- Create: `.github/workflows/release.yml`, `dist-workspace.toml`, `docs/release-ownership.md`
- Modify: `Cargo.toml` package metadata for the CLI binary

**Work:** Build Linux, macOS and Windows binaries with cargo-dist; add `[package.metadata.binstall]`; document tagging and ownership; dry-run a staging tag and install with `cargo binstall --git`.

---

### Task 5: Interop and sign-off (TAK Server done; GoATAK and ATAK open)

Live GUI verification is blocked by an iced damage-tracking panic ([#174](https://github.com/OpenHATOS/otakrs/issues/174)); the CLI interop below establishes the transport before the overlay returns.

Record CLI ⇄ TAK Server 5.9 and CLI ⇄ GoATAK results with versions, commands and sanitized output on [Interop Testing](Interop-Testing). ATAK mesh remains blocked by the missing Android runtime; record the gap. Sign off only when `just ci`, Bessemer Level 1, the CLI integration tests and the recorded interop runs pass.
