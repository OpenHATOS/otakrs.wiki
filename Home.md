# otakrs

otakrs is an open-source, MIT-licensed project building a **Team Awareness Kit (TAK)** implementation in Rust. The M0 workspace contains two crate scaffolds and API contracts. The protocol libraries, CLI, TUI, GUI, embeddable Wasm client and server are planned.

Compatibility targets:
- otakrs clients work with the **official Java TAK Server**.
- **ATAK-CIV (Android)**, iTAK and WinTAK work as clients of the otakrs server, with no plugin.

## Start here
| Section | What it contains |
|---|---|
| [Research](Research-TAK-Ecosystem) | The TAK ecosystem, prior art, and corrections to the source report |
| [Standards](Standards) | The wire formats and APIs that otakrs must match exactly (normative) |
| [Architecture Spec](Spec-Architecture) | Crates, apps, packaging and the interop strategy |
| [ADRs](Architecture-Decision-Records) | Decisions we have made, with context and consequences |
| [Web Services](Web-Services) | OpenAPI and AsyncAPI specs for the server's REST, auth and streaming interfaces |
| [RFCs](RFC-Process) | Proposed and accepted designs |
| [Roadmap](Roadmap) | Milestones M0–M8 and their implementation plans |
| [Guides](Development-Guide) | Development, packaging and interop testing |

## Identifiers
- Application ID (Flatpak, AppStream, desktop file): `io.github.openhatos.Otak`
- Container images: `ghcr.io/openhatos/otak-server`, `ghcr.io/openhatos/otak`
- Release artifacts: GitHub Releases on `OpenHATOS/otakrs`

## Conventions
- **Normative words:** "must", "should" and "may" on Standards pages have their RFC 2119 meaning.
- **Page names:** `ADR-NNNN-…` and `RFC-NNNN-…` pages are numbered in sequence. Numbers are never reused.
- **Implementation plans** are executable checklists. Agents and contributors tick them off in PRs.
