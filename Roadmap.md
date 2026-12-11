# Roadmap

Each milestone gets its own implementation plan. A plan is written only after the milestone before it is merged, so each plan builds on code that already works.

| M | Deliverable | Exit criteria | Plan |
|---|---|---|---|
| **M0** | Workspace, `otak-cot`, `otak-proto` | Golden vectors pass; fuzz runs are clean; wasm check passes | [Plan-M0-Core-Protocol](Plan-M0-Core-Protocol) |
| M1 | `otak-net` + CLI `send` / `listen` / `mesh`; cargo-dist + binstall | CLI exchanges CoT with GoATAK over TCP and TLS, and with ATAK over mesh | not written yet |
| M2 | `otak-pki`, `otak-marti` client, `otak-datapkg`; CLI `enroll` | CLI enrolls with the official TAK Server and streams on 8089 | not written yet |
| M3 | `otak-server` MVP; container, Compose, deb, rpm + systemd | The ATAK checklist passes: enroll by QR, SA both ways, data package | not written yet |
| M4 | `otak-client` state engine + `otak-tui`; TUI packaging | TUI shows live contacts from TAK Server and otak-server | not written yet |
| M5 | `otak-gui`; Flatpak `io.github.openhatos.Otak`, AppImage | GUI map shows ATAK units; Flatpak builds offline | not written yet |
| M6 | Server web API + `otak-wasm` (npm + embed example) | The embed page logs in, enrolls, shows live CoT ([RFC-0001](RFC-0001-Web-Client-API)) | not written yet |
| M7 | Helm (OCI at GHCR), multi-arch images, signed apt and dnf repos, release automation | A tag push publishes every format | not written yet |
| M8 | Mission API and sync, LDAP/OIDC groups, PostgreSQL, Federation v1, then v2 (gRPC) | ATAK mission sync works; federates with the official TAK Server | not written yet |

## Packaging matrix (target state)
| | binstall | deb | rpm | Flatpak | AppImage | OCI | Helm | Compose | npm |
|---|---|---|---|---|---|---|---|---|---|
| otak (CLI) | M1 | M1 | M1 | M5¹ | M1 | M1 | | | |
| otak-tui | M4 | M4 | M4 | M5¹ | M4 | M4 | | | |
| otak-gui | M5 | M5 | M5 | M5 | M5 | | | | |
| otak-server | | M3 | M3 | | | M3 | M7 | M3 | |
| otak-wasm | | | | | | | | | M6 |

¹ A single Flatpak (`io.github.openhatos.Otak`) ships the GUI as its main command. The CLI and TUI run with `flatpak run --command=otak` and `--command=otak-tui`.
