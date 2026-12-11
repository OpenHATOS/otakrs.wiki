# Roadmap

Each milestone gets its own implementation plan. M0 scaffolding is in place. Protocol implementation and all later deliverables are planned. A plan is written only after the milestone before it is merged, so each plan builds on code that already works.

| M | Deliverable | Exit criteria | Plan |
|---|---|---|---|
| **M0** | Workspace, `otak-cot`, `otak-proto` | `just ci` passes with real tests; [characterization replay](Characterization-Testing), bounded fuzz smoke runs, and Bessemer Level 1 pass | [Plan-M0-Core-Protocol](Plan-M0-Core-Protocol) |
| M1 | `otak-net` + CLI `send` / `listen` / `mesh`; dist + binstall and release ownership | CLI exchanges CoT with GoATAK over TCP and TLS, and with ATAK over mesh. A release installs through binstall. | not written yet |
| M2 | `otak-pki`, `otak-marti` client, `otak-datapkg`; CLI `enroll` | CLI enrolls with the official TAK Server and streams on 8089 | not written yet |
| M3 | `otak-server` MVP; container, Compose, deb, rpm + systemd | ATAK enrolls with native credentials, exchanges SA with the CLI, and round-trips a data package. Record iTAK and WinTAK results separately. | not written yet |
| M4 | `otak-client` state engine + `otak-tui`; TUI packaging | TUI shows live contacts from TAK Server and otak-server | not written yet |
| M5 | `otak-gui`; Flatpak `io.github.openhatos.Otak`, AppImage | GUI map shows ATAK units; Flatpak builds offline | not written yet |
| M6 | Server web API + `otak-wasm` (npm + embed example) | The embed page logs in and shows live CoT. The otakrs QR and connection-package flows pass. ([RFC-0001](RFC-0001-Web-Client-API)) | not written yet |
| M7 | Helm (OCI at GHCR), multi-arch images, signed apt and dnf repos, release automation | The release workflow publishes each supported format with smoke-test evidence, checksums, SBOMs and provenance | not written yet |
| M8 | Mission API and sync, LDAP groups, OIDC browser login and groups, PostgreSQL | ATAK mission sync works; LDAP and OIDC group mappings and PostgreSQL parity pass their acceptance matrix | not written yet |
| M9 | Federation v1, then v2 (gRPC) | Federates with the official TAK Server over v1 and v2 | not written yet |

See the [research backlog and spike plan](Research-Backlog-and-Spike-Plan) for open decisions, source links and milestone tracking. Work is tracked on the [OTAKrs project](https://github.com/orgs/OpenHATOS/projects/3): each milestone has a tracker issue with research, workstream epics and a sign-off issue that writes the next plan. Ordering uses GitHub blocked-by links.

## Packaging matrix (target state)
| | binstall | deb | rpm | Flatpak | AppImage | OCI | Helm | Compose | npm |
|---|---|---|---|---|---|---|---|---|---|
| otak (CLI) | M1 | M1 | M1 | M5¹ | M1 | M1 | | | |
| otak-tui | M4 | M4 | M4 | M5¹ | M4 | M4 | | | |
| otak-gui | M5 | M5 | M5 | M5 | M5 | | | | |
| otak-server | | M3 | M3 | | | M3 | M7 | M3 | |
| otak-wasm | | | | | | | | | M6 |

¹ A single Flatpak (`io.github.openhatos.Otak`) ships the GUI as its main command. The CLI and TUI run with `flatpak run --command=otak` and `--command=otak-tui`.
