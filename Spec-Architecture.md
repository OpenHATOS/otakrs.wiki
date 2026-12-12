# Spec: otakrs Architecture

*Status:* Accepted (living) · *Date:* 2026-12-11 · Research: [Research-TAK-Ecosystem](Research-TAK-Ecosystem)

## 1. Goals
1. Provide reusable Rust library crates that implement TAK-compatible CoT, TAK Protocol v1, transports, PKI enrollment, Marti REST and data packages.
2. Build a **CLI, TUI and GUI** client. Each one must work against the **official Java TAK Server** and against our server.
3. Build an **API server** that **ATAK-CIV** can enroll with, connect to, and exchange CoT and data packages with, with no plugin.
4. Provide a **WASM** module that a web page can embed. It talks to our server for login, certificates and live CoT.
5. Ship packages:
   - CLI, TUI and GUI: Flatpak, AppImage, deb/apt, rpm/dnf, OCI containers and `cargo binstall`.
   - Server: OCI container, Helm, Compose, deb/apt and rpm/dnf.

**Non-goals for v1:** ATAK-MIL features, Type-1 crypto, video (MediaMTX comes later), iOS and Windows packaging.

## 2. Planned workspace layout

The M0 members are `crates/otak-cot` and `crates/otak-proto`. Register additional members explicitly as their milestones land.
```
otakrs/
├─ crates/
│  ├─ otak-cot/       # CoT model, lossless XML, 2525 taxonomy            (wasm ✓)
│  ├─ otak-proto/     # protobuf, conversion, framing, negotiation         (wasm ✓)
│  ├─ otak-pki/       # keys, CSR, PKCS#12, CA issuance                     (wasm ✓ except CA store)
│  ├─ otak-datapkg/   # zip, manifest, .pref, enrollment URI/QR             (wasm ✓)
│  ├─ otak-marti/     # Marti REST types + reqwest client                   (wasm ✓)
│  ├─ otak-net/       # tokio TCP/TLS/multicast transports, reconnect, ping
│  ├─ otak-client/    # session + SA state store; transport is a trait      (wasm ✓ without `tokio`)
│  └─ otak-server-core/ # router, groups, auth, CA, Marti (axum), web API, sqlx
├─ apps/
│  ├─ otak/           # CLI (clap)
│  ├─ otak-tui/       # ratatui
│  ├─ otak-map/       # Iced desktop GUI (planned name: otak-gui)
│  ├─ otak-server/    # server binary
│  └─ otak-wasm/      # wasm-bindgen JS API + optional <otak-map>
├─ api/               # OpenAPI 3.1 + AsyncAPI 3.1 specs (see Web-Services)
├─ packaging/         # flatpak/ appimage/ deb/ rpm/ containers/ helm/ compose/ systemd/
├─ tak-gov/           # git-ignored local tak.gov downloads (never committed)
├─ testdata/          # golden CoT, protobuf and Marti captures
└─ xtask/             # `cargo xtask dist <format>`
```
**Dependency direction:** `cot ← proto ← {net, client, server}`. `pki`, `datapkg` and `marti` are side crates. `crates/` never depends on `apps/`. CI enforces the wasm builds with `cargo check --target wasm32-unknown-unknown`.

## 3. Component responsibilities
| Component | Talks to | Key behaviours |
|---|---|---|
| CLI `otak` | TAK Server, otak-server, mesh | `send`, `listen`, `mesh`, `enroll`, `datapkg build/inspect`, `probe` (ports, version, negotiation) |
| TUI `otak-tui` | same | Contact list, CoT log, chat, marker table, connection manager |
| Iced GUI `otak-map` | same | Map with 2525 symbols, self-SA from gpsd or manual position, markers, chat, data packages |
| Server | ATAK, iTAK, WinTAK, otakrs clients, browser | Stream router with group filtering, negotiation, enrollment CA, Marti subset, connection packages and QR, web API |
| WASM | otak-server, and the official TAK Server for core features | Login (`/oauth/token`), live CoT over `/takproto/1`, and on otak-server also enrollment tokens, QR codes and connection packages. Optional map element. ([ADR-0012](ADR-0012-TAK-Compatible-Web-Auth-and-Stream), [Web-Services](Web-Services)) |

## 4. Decisions
See [Architecture Decision Records](Architecture-Decision-Records): ADR-0001 through ADR-0013. [ADR-0013](ADR-0013-Iced-Rust-GUIs) requires Iced for all Rust GUIs. Keep the shared engine and Wasm API GUI-independent.

## 5. Interop strategy
See [Interop-Testing](Interop-Testing). In short:
- golden vectors from real ATAK and TAK Server captures,
- GoATAK in CI,
- official TAK Server tests run locally until an approved CI source is available,
- a manual ATAK checklist for each server milestone.

## 6. Roadmap
See [Roadmap](Roadmap).

## 7. Open questions
1. ~~Is the official TAK Server available?~~ **Yes, locally:** TAK Server 5.9 and ATAK-CIV 5.9.0.4 are in `tak-gov/`. **Still open:** a private registry so that CI can pull the TAK Server image.
2. Does GeoChat ship in M4 (TUI), or after the GUI?
3. Which licence-compatible MIL-STD-2525 symbol set should we use (M5)?
