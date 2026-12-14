# Roadmap

M0–M9 establish the protocol, clients and services. The Iced map and HTTP archive prototype are a starting point, not proof of native TAK compatibility. All Rust GUIs use Iced ([ADR-0013](ADR-0013-Iced-Rust-GUIs)).

| M | Deliverable | Exit criteria | Plan |
|---|---|---|---|
| **M0** ✅ | Workspace, `otak-cot`, `otak-proto` | `just ci` passes with real tests; [characterization replay](Characterization-Testing), bounded fuzz smoke runs, and Bessemer Level 1 pass | [Plan-M0-Core-Protocol](Plan-M0-Core-Protocol) · complete 2026-12-12 |
| M1 | `otak-net` + CLI `send` / `listen` / `mesh`; dist + binstall and release ownership | CLI exchanges CoT with GoATAK over TCP and TLS, and with ATAK over mesh. A release installs through binstall. | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M2 | `otak-pki`, `otak-marti` client, `otak-datapkg`; CLI `enroll` | CLI enrolls with the official TAK Server and streams on 8089 | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M3 | `otak-server` MVP; container, Compose, deb, rpm + systemd | ATAK enrolls with native credentials, exchanges SA with the CLI, and round-trips a data package. Record iTAK and WinTAK results separately. | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M4 | `otak-client` state engine + `otak-tui`; TUI packaging | TUI shows live contacts from TAK Server and otak-server | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M5 | Iced desktop (`apps/otak-map`, planned `otak-gui`); Flatpak `io.github.openhatos.Otak`, AppImage | GUI map shows ATAK units; Flatpak builds offline | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M6 | Server web API + `otak-wasm` (npm + embed example) | The embed page logs in and shows live CoT. The otakrs QR and connection-package flows pass. ([RFC-0001](RFC-0001-Web-Client-API)) | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M7 | Helm (OCI at GHCR), multi-arch images, signed apt and dnf repos, release automation | The release workflow publishes each supported format with smoke-test evidence, checksums, SBOMs and provenance | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M8 | Mission API and sync, LDAP groups, OIDC browser login and groups, PostgreSQL | ATAK mission sync works; LDAP and OIDC group mappings and PostgreSQL parity pass their acceptance matrix | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| M9 | Federation v1, then v2 (gRPC) | Federates with the official TAK Server over v1 and v2 | [Plan-M1-Transport-and-CLI](Plan-M1-Transport-and-CLI) |
| [M10](https://github.com/OpenHATOS/otakrs/milestone/12) | WinTAK desktop parity · [#129](https://github.com/OpenHATOS/otakrs/issues/129) | Verify core Iced workflows on Windows and Linux, including offline maps, accessibility and native exchange with WinTAK. | Sign-off [#170](https://github.com/OpenHATOS/otakrs/issues/170) |
| [M11](https://github.com/OpenHATOS/otakrs/milestone/13) | TAK Server parity · [#130](https://github.com/OpenHATOS/otakrs/issues/130) | Compare routing, permissions, administration, profiles, missions, history, WebTAK, federation and recovery with TAK Server 5.9. | Sign-off [#171](https://github.com/OpenHATOS/otakrs/issues/171) |
| [M12](https://github.com/OpenHATOS/otakrs/milestone/14) | Optional extensions and parity verification · [#131](https://github.com/OpenHATOS/otakrs/issues/131) | Publish the four client/server pairings and separate results for all 18 optional WinTAK packages. Keep failures and untested cases open. | Sign-off [#172](https://github.com/OpenHATOS/otakrs/issues/172) |

## Parity evidence

Compare WinTAK-CIV 5.9.0.139 and the Iced GUI against both TAK Server 5.9 RELEASE-24 and otak-server. Start with the clean WinTAK profile in [#132](https://github.com/OpenHATOS/otakrs/issues/132). M10 and M11 can proceed independently as prerequisites land. M12 sign-off depends on both. Report core workflows separately from optional plugins; equivalent behavior does not imply binary compatibility.

See the [research backlog and spike plan](Research-Backlog-and-Spike-Plan) for open decisions, source links and milestone tracking. Work is tracked on the [OTAKrs project](https://github.com/orgs/OpenHATOS/projects/3): each tracker links its workstreams and exit criteria. Ordering uses GitHub blocked-by links.

## M0 evidence (2026-12-12)

M0 is signed off with one recorded gap: ATAK-CIV runtime capture.

`otak-cot` parses and re-serializes CoT XML losslessly, including plugin detail, CDATA and sparse fields, and converts to TAK Protocol v1 under [RFC-0002](RFC-0002-Lossless-Detail-Promotion). `otak-proto` generates its own messages, frames mesh and stream v0/v1 with bounded buffering, and runs a sans-IO version negotiation. `just ci` passes 75 Rust tests, the Wasm check and the contracts check; Bessemer Level 1 now gates CI on error findings.

Gaps: fixtures in `testdata/` are synthetic, not product captures. ATAK-CIV runtime access is still blocked (#3 notes), so the [characterization baseline](Characterization-Testing#m0-baseline) lacks live ATAK and TAK Server transcripts. Bounded fuzz smoke runs (60 s per target) found two parser defects. The first was names that parse but cannot be written back. The second (2026-12-14, `cot_xml`) was attribute and element names cut at the first colon, so `xml:lang` became `lang`. Both are fixed and pinned by regression tests and corpus seeds. A nightly workflow (`.github/workflows/fuzz.yml`) repeats the 60 s runs for `cot_xml`, `mesh`, `stream_v0` and `stream_v1`. After the fix all four targets ran 60 s without a crash. Per-fixture provenance is in [testdata/README.md](https://github.com/OpenHATOS/otakrs/blob/main/testdata/README.md). Results are recorded with the M0 sign-off in [#37](https://github.com/OpenHATOS/otakrs/issues/37).

## Packaging matrix (target state)
| | binstall | deb | rpm | Flatpak | AppImage | OCI | Helm | Compose | npm |
|---|---|---|---|---|---|---|---|---|---|
| otak (CLI) | M1 | M1 | M1 | M5¹ | M1 | M1 | | | |
| otak-tui | M4 | M4 | M4 | M5¹ | M4 | M4 | | | |
| otak-gui | M5 | M5 | M5 | M5 | M5 | | | | |
| otak-server | | M3 | M3 | | | M3 | M7 | M3 | |
| otak-wasm | | | | | | | | | M6 |

¹ A single Flatpak (`io.github.openhatos.Otak`) ships the GUI as its main command. The CLI and TUI run with `flatpak run --command=otak` and `--command=otak-tui`.
