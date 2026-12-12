# Architecture Decision Records

Each ADR records one decision: its context, the decision and its consequences. A superseded ADR stays in place and links to the ADR that replaces it. To propose a new decision, write an [RFC](RFC-Process); an accepted RFC produces an ADR.

| ADR | Title | Status |
|---|---|---|
| [0001](ADR-0001-Lossless-Detail-Model) | Store `<detail>` as ordered raw elements | Accepted |
| [0002](ADR-0002-Own-Proto-Definitions) | Write our own `.proto` files and generate them with prost + protox | Accepted |
| [0003](ADR-0003-Sans-IO-Protocol-Core) | Keep framing and negotiation sans-IO | Accepted |
| [0004](ADR-0004-Rustls-Only) | Use rustls for all TLS; never OpenSSL | Accepted |
| [0005](ADR-0005-Browser-Session-Transport) | The browser client uses a session plus a WebSocket, not mTLS | Superseded by 0012 |
| [0006](ADR-0006-Storage-SQLite-Default-Postgres-Optional) | Storage is SQLite by default; PostgreSQL behind a feature | Accepted |
| [0007](ADR-0007-TAK-Default-Ports) | The server listens on the standard TAK ports | Accepted |
| [0008](ADR-0008-GUI-egui-walkers) | The GUI uses eframe/egui with the walkers map | Superseded by [ADR-0013](ADR-0013-Iced-Rust-GUIs) |
| [0009](ADR-0009-Release-Tooling) | Packaging tool for each format | Accepted |
| [0010](ADR-0010-Toolchain-and-License) | Edition 2024, MSRV 1.85, MIT | Accepted |
| [0011](ADR-0011-Identifiers-and-Registry) | App ID `io.github.openhatos.Otak`; publish to GHCR and GitHub Releases | Accepted |
| [0012](ADR-0012-TAK-Compatible-Web-Auth-and-Stream) | Web clients use TAK-compatible OAuth and `/takproto/1` | Accepted |
| [0013](ADR-0013-Iced-Rust-GUIs) | Use Iced for every Rust GUI | Accepted |
| [0014](ADR-0014-Lossless-Detail-Promotion) | Preserve repeated detail elements in XML | Accepted |

Template: copy any ADR page, take the next number and set *Status* to `Proposed`.
