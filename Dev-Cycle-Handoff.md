# Dev cycle handoff

*Audience:* the agent that manages the otakrs development cycle · *Date:* 2026-12-11 · *Repo state:* `main` at `3b2dc92` (M0 scaffold only, zero Rust tests)

This page tells you what otakrs is, where the plans and rules live, how the work is tracked, and how to move it from milestone to milestone. External links are absolute; in-page links use anchors. Refresh the header, section 4 and section 5 at every milestone exit.

## 1. Your role

You run the dev cycle. You do not decide the product scope alone.

- Keep the [OTAKrs project](https://github.com/orgs/OpenHATOS/projects/3) accurate: status, dependencies, sub-issues and milestones.
- Pick unblocked work in priority order inside the active milestone. Use the cross-milestone exception in section 5 for next-milestone research.
- Implement or assign the chosen work and drive PRs to green CI.
- At each milestone exit, collect the evidence, write the next milestone plan on the wiki, and turn its draft tasks into issues.
- Escalate to the maintainer for the items in [section 9](#9-decisions-that-need-the-maintainer).
- When no agent-actionable work remains, stop and report. Do not invent scope or pull later-milestone tasks forward. The maintainer merges PRs until [#36](https://github.com/OpenHATOS/otakrs/issues/36) lands the review policy; never push to `main` or merge your own PR.

## 2. What otakrs is

otakrs is an open-source Team Awareness Kit (TAK) implementation in Rust. It has these parts:

- protocol libraries: CoT, TAK Protocol v1, transports, PKI enrollment, Marti REST and data packages
- CLI, TUI and GUI clients that work with the official Java TAK Server and with our server
- `otak-server`, which stock ATAK-CIV can enroll with and use with no plugin
- a Wasm module for web pages
- packages for every channel: binstall, deb, rpm, Flatpak, AppImage, OCI, Helm, Compose and npm

Non-goals for v1: ATAK-MIL features, Type-1 crypto, video, and iOS and Windows packaging. See [Spec: Architecture](https://github.com/OpenHATOS/otakrs/wiki/Spec-Architecture).

Identifiers: the app ID is `io.github.openhatos.Otak`, and images go to `ghcr.io/openhatos/*` ([ADR-0011](https://github.com/OpenHATOS/otakrs/wiki/ADR-0011-Identifiers-and-Registry)). The license is MIT ([ADR-0010](https://github.com/OpenHATOS/otakrs/wiki/ADR-0010-Toolchain-and-License)).

## 3. Where things live

| What | Where |
|---|---|
| Code | [github.com/OpenHATOS/otakrs](https://github.com/OpenHATOS/otakrs). Libraries in `crates/`, applications in `apps/` |
| Machine-readable API contracts | [`api/`](https://github.com/OpenHATOS/otakrs/tree/main/api): `openapi/marti-api.yaml`, `openapi/otak-api.yaml`, `asyncapi/tak-streams.yaml` |
| Research, standards, specs, ADRs, RFCs, plans, guides | [Wiki](https://github.com/OpenHATOS/otakrs/wiki) (clone `https://github.com/OpenHATOS/otakrs.wiki.git`). **Do not put these in a repo `docs/` folder.** |
| Work tracking | [OTAKrs project](https://github.com/orgs/OpenHATOS/projects/3), [issues](https://github.com/OpenHATOS/otakrs/issues), [milestones](https://github.com/OpenHATOS/otakrs/milestones) |
| Agent rules | [`AGENTS.md`](https://github.com/OpenHATOS/otakrs/blob/main/AGENTS.md), [`CONTRIBUTING.md`](https://github.com/OpenHATOS/otakrs/blob/main/CONTRIBUTING.md), [`SECURITY.md`](https://github.com/OpenHATOS/otakrs/blob/main/SECURITY.md) |
| Local official TAK downloads | `tak-gov/` (git-ignored). TAK Server 5.9 RELEASE24 and ATAK-CIV 5.9.0.4. Never commit these or raw captures. |

### Wiki map

**Start here:** [Home](https://github.com/OpenHATOS/otakrs/wiki) · [Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) · [Plan M0 Core Protocol](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol) · [Research backlog and spike plan](https://github.com/OpenHATOS/otakrs/wiki/Research-Backlog-and-Spike-Plan)

**Research**
- [TAK Ecosystem](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-Ecosystem)
- [tak.gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)
- [TAK Server 5.9 Endpoints](https://github.com/OpenHATOS/otakrs/wiki/Reference-TAK-Server-5.9-Endpoints) (443 upstream endpoints)
- [TAK capture lab](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-Capture-Lab)
- [Certificate enrollment](https://github.com/OpenHATOS/otakrs/wiki/Research-Certificate-Enrollment)
- [Protocol toolchain](https://github.com/OpenHATOS/otakrs/wiki/Research-Protocol-Toolchain)
- [MIL-STD-2525 symbols](https://github.com/OpenHATOS/otakrs/wiki/Research-MIL-STD-2525-Symbols)

**Standards** (the wire rules otakrs commits to: [index](https://github.com/OpenHATOS/otakrs/wiki/Standards))
- [CoT XML](https://github.com/OpenHATOS/otakrs/wiki/Standard-CoT-XML)
- [TAK Protocol v1](https://github.com/OpenHATOS/otakrs/wiki/Standard-TAK-Protocol-v1)
- [Framing](https://github.com/OpenHATOS/otakrs/wiki/Standard-Framing)
- [Stream Negotiation](https://github.com/OpenHATOS/otakrs/wiki/Standard-Stream-Negotiation)
- [Ports and Marti API](https://github.com/OpenHATOS/otakrs/wiki/Standard-Ports-and-Marti-API)
- [Certificate Enrollment](https://github.com/OpenHATOS/otakrs/wiki/Standard-Certificate-Enrollment)
- [Data Packages](https://github.com/OpenHATOS/otakrs/wiki/Standard-Data-Packages)

**Specs**
- [Architecture](https://github.com/OpenHATOS/otakrs/wiki/Spec-Architecture)
- [Web Services](https://github.com/OpenHATOS/otakrs/wiki/Web-Services)

**Decisions** ([ADR index](https://github.com/OpenHATOS/otakrs/wiki/Architecture-Decision-Records))

| ADR | Decision |
|---|---|
| [0001](https://github.com/OpenHATOS/otakrs/wiki/ADR-0001-Lossless-Detail-Model) | `<detail>` is an ordered list of raw elements (lossless) |
| [0002](https://github.com/OpenHATOS/otakrs/wiki/ADR-0002-Own-Proto-Definitions) | Own hand-written `.proto` files, generated with protox (no system protoc) |
| [0003](https://github.com/OpenHATOS/otakrs/wiki/ADR-0003-Sans-IO-Protocol-Core) | Sans-IO protocol core |
| [0004](https://github.com/OpenHATOS/otakrs/wiki/ADR-0004-Rustls-Only) | rustls only (aws-lc-rs), p12-keystore, rcgen |
| [0005](https://github.com/OpenHATOS/otakrs/wiki/ADR-0005-Browser-Session-Transport) | Superseded by 0012 |
| [0006](https://github.com/OpenHATOS/otakrs/wiki/ADR-0006-Storage-SQLite-Default-Postgres-Optional) | SQLite by default; PostgreSQL behind a feature |
| [0007](https://github.com/OpenHATOS/otakrs/wiki/ADR-0007-TAK-Default-Ports) | TAK default ports |
| [0008](https://github.com/OpenHATOS/otakrs/wiki/ADR-0008-GUI-egui-walkers) | Superseded by [ADR-0013](ADR-0013-Iced-Rust-GUIs) |
| [0009](https://github.com/OpenHATOS/otakrs/wiki/ADR-0009-Release-Tooling) | Packaging tool for each format |
| [0010](https://github.com/OpenHATOS/otakrs/wiki/ADR-0010-Toolchain-and-License) | Toolchain and MIT license |
| [0011](https://github.com/OpenHATOS/otakrs/wiki/ADR-0011-Identifiers-and-Registry) | Identifiers and registry |
| [0012](https://github.com/OpenHATOS/otakrs/wiki/ADR-0012-TAK-Compatible-Web-Auth-and-Stream) | Browser uses TAK-compatible `/oauth/token` and `/takproto/1` |
| [0013](ADR-0013-Iced-Rust-GUIs) | All Rust GUIs use Iced |

**RFCs:** [Process](https://github.com/OpenHATOS/otakrs/wiki/RFC-Process) · [RFC-0001 Web Client API](https://github.com/OpenHATOS/otakrs/wiki/RFC-0001-Web-Client-API)

**Guides**
- [Development](https://github.com/OpenHATOS/otakrs/wiki/Development-Guide)
- [Packaging](https://github.com/OpenHATOS/otakrs/wiki/Packaging-Guide)
- [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing)
- [Characterization Testing](https://github.com/OpenHATOS/otakrs/wiki/Characterization-Testing)

## 4. Milestones

The [Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) is the source of truth for scope and exit criteria. Each milestone has one tracker issue. The tracker's sub-issues are the research tracker, the workstream epics and the next-plan issue. M1–M8 combine the sign-off and the next plan in one tracker child (for example [#85](https://github.com/OpenHATOS/otakrs/issues/85)). M0 splits them: sign-off [#60](https://github.com/OpenHATOS/otakrs/issues/60) is a child of epic [#54](https://github.com/OpenHATOS/otakrs/issues/54), and Plan-M1 [#61](https://github.com/OpenHATOS/otakrs/issues/61) is a tracker child. GitHub allows one parent per sub-issue.

| M | Deliverable | Exit criteria | Milestone | Tracker | Research | Sign-off / next plan |
|---|---|---|---|---|---|---|
| **M0** | Workspace, `otak-cot`, `otak-proto` | `just ci` with real tests; characterization replay, bounded fuzz smoke runs and Bessemer Level 1 pass | [1](https://github.com/OpenHATOS/otakrs/milestone/1) | [#37](https://github.com/OpenHATOS/otakrs/issues/37) | [#21](https://github.com/OpenHATOS/otakrs/issues/21) | [#60](https://github.com/OpenHATOS/otakrs/issues/60), then Plan-M1 [#61](https://github.com/OpenHATOS/otakrs/issues/61), blocked by #60 and #22 |
| M1 | `otak-net`, CLI `send`/`listen`/`mesh`, dist + binstall | CLI exchanges CoT with GoATAK over TCP and TLS and with ATAK over mesh; a release installs through binstall | [2](https://github.com/OpenHATOS/otakrs/milestone/2) | [#62](https://github.com/OpenHATOS/otakrs/issues/62) | [#22](https://github.com/OpenHATOS/otakrs/issues/22) | [#85](https://github.com/OpenHATOS/otakrs/issues/85) |
| M2 | `otak-pki`, `otak-marti` client, `otak-datapkg`, CLI `enroll` | CLI enrolls with the official TAK Server and streams on 8089 | [3](https://github.com/OpenHATOS/otakrs/milestone/3) | [#86](https://github.com/OpenHATOS/otakrs/issues/86) | [#23](https://github.com/OpenHATOS/otakrs/issues/23) | [#91](https://github.com/OpenHATOS/otakrs/issues/91) |
| M3 | `otak-server` MVP; container, Compose, deb, rpm + systemd | ATAK enrolls natively, exchanges SA with the CLI and round-trips a data package; iTAK and WinTAK recorded separately | [4](https://github.com/OpenHATOS/otakrs/milestone/4) | [#92](https://github.com/OpenHATOS/otakrs/issues/92) | [#24](https://github.com/OpenHATOS/otakrs/issues/24) | [#99](https://github.com/OpenHATOS/otakrs/issues/99) |
| M4 | `otak-client` state engine, `otak-tui` | TUI shows live contacts from TAK Server and otak-server | [5](https://github.com/OpenHATOS/otakrs/milestone/5) | [#100](https://github.com/OpenHATOS/otakrs/issues/100) | [#25](https://github.com/OpenHATOS/otakrs/issues/25) | [#104](https://github.com/OpenHATOS/otakrs/issues/104) |
| M5 | Iced `otak-map` (planned `otak-gui`), Flatpak, AppImage | GUI map shows ATAK units; Flatpak builds offline | [6](https://github.com/OpenHATOS/otakrs/milestone/6) | [#105](https://github.com/OpenHATOS/otakrs/issues/105) | [#26](https://github.com/OpenHATOS/otakrs/issues/26) | [#109](https://github.com/OpenHATOS/otakrs/issues/109) |
| M6 | Server web API, `otak-wasm` | Embed page logs in and shows live CoT; QR and connection-package flows pass | [7](https://github.com/OpenHATOS/otakrs/milestone/7) | [#110](https://github.com/OpenHATOS/otakrs/issues/110) | [#27](https://github.com/OpenHATOS/otakrs/issues/27) | [#115](https://github.com/OpenHATOS/otakrs/issues/115) |
| M7 | Helm, multi-arch images, signed apt/dnf, release automation | Each format publishes with smoke tests, checksums, SBOMs and provenance | [8](https://github.com/OpenHATOS/otakrs/milestone/8) | [#116](https://github.com/OpenHATOS/otakrs/issues/116) | [#28](https://github.com/OpenHATOS/otakrs/issues/28) | [#120](https://github.com/OpenHATOS/otakrs/issues/120) |
| M8 | Mission API, LDAP, OIDC, PostgreSQL | ATAK mission sync works; identity and PostgreSQL acceptance matrix passes | [9](https://github.com/OpenHATOS/otakrs/milestone/9) | [#121](https://github.com/OpenHATOS/otakrs/issues/121) | [#29](https://github.com/OpenHATOS/otakrs/issues/29) | [#125](https://github.com/OpenHATOS/otakrs/issues/125) |
| M9 | Federation v1, then v2 (gRPC) | Federates with the official TAK Server over v1 and v2 | [10](https://github.com/OpenHATOS/otakrs/milestone/10) | [#126](https://github.com/OpenHATOS/otakrs/issues/126) | spike [#20](https://github.com/OpenHATOS/otakrs/issues/20) | — |
| M10 | WinTAK desktop parity | Verify core Iced workflows on Windows and Linux, including offline maps, accessibility and native exchange with WinTAK. | [12](https://github.com/OpenHATOS/otakrs/milestone/12) | [#129](https://github.com/OpenHATOS/otakrs/issues/129) | [#132](https://github.com/OpenHATOS/otakrs/issues/132) | [#170](https://github.com/OpenHATOS/otakrs/issues/170) |
| M11 | TAK Server parity | Compare routing, permissions, administration, profiles, missions, history, WebTAK, federation and recovery with TAK Server 5.9. | [13](https://github.com/OpenHATOS/otakrs/milestone/13) | [#130](https://github.com/OpenHATOS/otakrs/issues/130) | [Evidence](Research-Backlog-and-Spike-Plan) | [#171](https://github.com/OpenHATOS/otakrs/issues/171) |
| M12 | Optional extensions and parity verification | Publish the four client/server pairings and separate results for all 18 optional WinTAK packages. Keep failures and untested cases open. | [14](https://github.com/OpenHATOS/otakrs/milestone/14) | [#131](https://github.com/OpenHATOS/otakrs/issues/131) | [Evidence](Research-Backlog-and-Spike-Plan) | [#172](https://github.com/OpenHATOS/otakrs/issues/172) |
| — | Project workflow (repo hygiene) | — | [11](https://github.com/OpenHATOS/otakrs/milestone/11) | [#30](https://github.com/OpenHATOS/otakrs/issues/30) | — | — |

**Level of detail:** M0 and M1 have one issue per task. M2–M9 have a research tracker, research spikes, workstream epics whose bodies list draft tasks as checklists, and a sign-off issue. Do not create per-task issues for M2–M9 before their plan is written. The Roadmap rule is that a milestone plan is written only after the previous milestone merges. The next plan depends on the next milestone's research tracker, so run next-milestone research during the current milestone.

## 5. Current state and the M0 critical path

M0 is in progress. Treat the Iced map and HTTP archive as prototype work, not M0 sign-off. Completed research: [#3](https://github.com/OpenHATOS/otakrs/issues/3) capture lab, [#7](https://github.com/OpenHATOS/otakrs/issues/7) toolchain, [#11](https://github.com/OpenHATOS/otakrs/issues/11) certificate enrollment, and the [#15](https://github.com/OpenHATOS/otakrs/issues/15) symbol evidence pass. The remaining spikes create the evidence that the M0 tasks depend on.

**Agent-actionable now**

| Issue | Description |
|---|---|
| [#4](https://github.com/OpenHATOS/otakrs/issues/4) | CoT XML fidelity and timestamp boundaries. Ready after #3. |
| [#5](https://github.com/OpenHATOS/otakrs/issues/5) | Repeated detail and protobuf field presence. Needs an RFC or capture before #45 freezes the conversion API. |
| [#6](https://github.com/OpenHATOS/otakrs/issues/6) | Stream negotiation and decoder buffering. Ready after #3. |
| [#8](https://github.com/OpenHATOS/otakrs/issues/8), [#9](https://github.com/OpenHATOS/otakrs/issues/9) | M1 spikes. Start early because [#22](https://github.com/OpenHATOS/otakrs/issues/22) blocks Plan-M1 [#61](https://github.com/OpenHATOS/otakrs/issues/61). |
| [#15](https://github.com/OpenHATOS/otakrs/issues/15) | M5 GUI spike. Evidence collected; the symbol-source decision is pending. Feeds epic [#106](https://github.com/OpenHATOS/otakrs/issues/106). |
| [#32](https://github.com/OpenHATOS/otakrs/issues/32), [#33](https://github.com/OpenHATOS/otakrs/issues/33) | Project workflow. #32's blocker #31 is closed. |
| [#36](https://github.com/OpenHATOS/otakrs/issues/36) | CODEOWNERS only. Branch protection needs the maintainer. |

**Waiting on the maintainer**

| Issue | Blocker |
|---|---|
| [#10](https://github.com/OpenHATOS/otakrs/issues/10) | Permission and named owner for official TAK artifacts in CI. |
| [#34](https://github.com/OpenHATOS/otakrs/issues/34) | Enable Discussions for the RFC process. |
| [#35](https://github.com/OpenHATOS/otakrs/issues/35) | Project settings UI, views and automations. |
| [#36](https://github.com/OpenHATOS/otakrs/issues/36) | Branch protection and the merge policy. |

**Blocked research paths**

- Server API: [#16](https://github.com/OpenHATOS/otakrs/issues/16) ← [#12](https://github.com/OpenHATOS/otakrs/issues/12). #3 and #11 are closed; #12 is blocked on Android runtime access (`needs:capture`).
- GUI: [#106](https://github.com/OpenHATOS/otakrs/issues/106) ← [#104](https://github.com/OpenHATOS/otakrs/issues/104) (M4 exit) and [#15](https://github.com/OpenHATOS/otakrs/issues/15) (evidence ready, decision pending).

**Critical path**

`#3 → #4 → #39 → #40 → #41 → #45 → #49/#50 → #57 → #59 → #60 → #61`, with `#61` also blocked by `#22`. `#3` and `#7` are closed; `#4`, `#5`, `#6` and `#44` are Ready. This table is the authoritative M0 dependency set; it is derived from native blocked-by links.

| Issue | Blocked by |
|---|---|
| #4 | #3 |
| #5 | #3, #4 |
| #6 | #3 |
| #39 | #4, #7 |
| #40 | #39, #4 |
| #41 | #40 |
| #42 | #39 |
| #44 | #7 |
| #45 | #41, #44, #5 |
| #46 | #3, #5 |
| #47 | #39, #4 |
| #49 | #45 |
| #50 | #45, #6 |
| #51 | #50 |
| #52 | #40 |
| #53 | #50, #52, #6 |
| #55 | #3, #40 |
| #56 | #39 |
| #57 | #40, #49, #50 |
| #58 | #46, #55 |
| #59 | #57 |
| #60 | #21, #41, #42, #45, #46, #47, #49, #51, #53, #55, #56, #58, #59 |
| #61 | #60, #22 |

**M0 epics**

| Epic | Issues |
|---|---|
| [#38](https://github.com/OpenHATOS/otakrs/issues/38) otak-cot | #39–#42 |
| [#43](https://github.com/OpenHATOS/otakrs/issues/43) otak-proto conversion | #44–#47 |
| [#48](https://github.com/OpenHATOS/otakrs/issues/48) framing and negotiation | #49–#53 |
| [#54](https://github.com/OpenHATOS/otakrs/issues/54) characterization, fuzzing and sign-off | #55–#60 |

Each M0 task maps to a numbered task in [Plan M0](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol). The plan gives the exact interfaces and the failing tests to write first.

## 6. Tracking conventions

**Hierarchy** uses native sub-issues. An issue has one parent.

```
Milestone tracker → research tracker → spikes
                  → epics → tasks
                  → next-plan issue
```

M1 and later put sign-off and the next plan in one tracker child. M0 splits them: #60 is under epic #54; #61 is a tracker child.

**Ordering** uses native "blocked by" dependencies. Issue bodies also list the blockers in a Dependencies section. Keep both in sync.

**Issue types**
- `Task`: spikes, tasks and trackers
- `Feature`: epics and user-visible capability
- `Bug`: defects

**Labels**

| Group | Labels |
|---|---|
| kind | `kind:tracker`, `kind:epic`, `kind:spike` |
| area (crates) | `area:cot`, `area:proto`, `area:net`, `area:pki`, `area:marti`, `area:datapkg`, `area:client`, `area:server` |
| area (apps) | `area:cli`, `area:tui`, `area:gui`, `area:wasm` |
| area (cross-cutting) | `area:api-contracts`, `area:interop`, `area:packaging`, `area:ci`, `area:docs` |
| gates | `needs:capture` (waiting for product evidence), `needs:rfc`, `needs:decision` |
| risk | `security`, `wire-format` |
| priority | `P0` (blocks milestone exit, including every blocker of sign-off), `P1` (in scope), `P2` (stretch) |

The `wire-format` label means the PR must include a regression test and a matching standards page update. Relabel an issue to P0 as soon as it becomes a blocker of sign-off, even if it started as P1.

**Issue body template:** Objective · Scope (checklist) · Acceptance · Dependencies · Links. Do not repeat the same link.

**Project fields**

| Field | Values |
|---|---|
| Status | Backlog → Ready → In Progress → In Review → Done, and Blocked |
| Priority | P0, P1, P2 |
| Size | XS–XL |
| Workstream | Protocol, Transport, PKI & Marti, Server, Clients, Web, Release, Interop, Project |

**Status rules**
- Set **In Progress** when you start work.
- Set **Blocked** while any blocked-by issue is open.
- Set **Ready** when the last blocker closes.
- Set **In Review** when a PR is open.
- Set **Done** when the issue is closed.

Until [#35](https://github.com/OpenHATOS/otakrs/issues/35) turns on the built-in workflows, set these by hand. Verify the status before you pick an issue.

## 7. The dev cycle

### For each task

1. Choose the highest-priority **Ready** issue in the active milestone. Verify the status, set it to In Progress. The exception is a next-milestone research spike that blocks the next plan (section 5).
2. Read the issue, its epic, the plan task and the linked standards and ADRs. If a decision is missing, stop and see [section 9](#9-decisions-that-need-the-maintainer).
3. Branch from `main`. Never commit directly to `main`.
4. Write the failing tests first, then implement.
5. Follow the [AGENTS.md](https://github.com/OpenHATOS/otakrs/blob/main/AGENTS.md) rules:
   - Run `just ci` before you submit.
   - Pair each wire behavior change with a regression test and a standards page update.
   - Label fixture provenance. Use only redistributable, sanitized data.
   - Update `api/` when you change an HTTP or WebSocket interface.
   - Keep protocol parsing independent of network I/O.
6. Open a PR with a Conventional Commits title and commit messages that links the issue (`Closes #n`). Set the issue to In Review. Do not merge your own PR while #36 is open; request maintainer review.
7. When the maintainer merges, confirm the issue is closed. Find the issues it blocked and set each one to Ready if it has no other open blocker. Tick the matching checklist line in the epic and the research tracker.

### For each spike

Spikes produce evidence and decisions, not production code.

1. Comment the evidence record on the spike issue:
   - the decision
   - the product and version, direction and configuration
   - reproduction steps and fixture provenance
   - the intended regression assertion
2. Write the durable record on the owning research page, or on the plan or standard page that it changes. If no page owns it, add a research page and link it.
3. Link the record from the spike and tick the research tracker checklist line.
4. Close the spike and set it to Done. If a maintainer decision remains, leave it open with `needs:decision` and escalate.
5. When a spike changes a plan or a standard, update that page in the same step. If a downstream issue's scope changes, edit that issue.

Use the [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) evidence labels: source inspection, generated vector, product capture, implementation result.

### At milestone exit

The sign-off issue is the last one. M1 and later combine it with the next plan; M0 uses #60 and #61.

1. Confirm each exit criterion from the Roadmap with evidence:
   - passing replay tests
   - live peer results that name the otakrs commit and peer version
   - recorded capture gaps
2. Confirm the next milestone's research tracker is closed. The next plan depends on it.
3. Update the Roadmap row with links to the evidence.
4. For M10–M12, use the linked parity sign-offs rather than assuming a linear successor. For milestones with a next-plan issue, write `Plan-Mn+1-<Name>` on the wiki in the format of [Plan M0](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol): goal, architecture, global constraints, review focus, and numbered tasks with interfaces and failing tests. Add it to the Roadmap Plan column and `_Sidebar`.
5. Turn the next milestone's epic checklist lines into sub-issues. Use the body template, labels, milestone, type and blocked-by links. Add them to the project with Status, Priority, Size and Workstream. Edit or close any epic that the plan changed.
6. Close the sign-off issue, the epics, the research tracker, the milestone tracker and the milestone.
7. Refresh this page: the header repo state, section 4 IDs and section 5 readiness and dependency table.

### Useful commands

Run these against `OpenHATOS/otakrs`. The project ID is `PVT_kwDOFcfrdM4BvgxW`.

```sh
# Create an issue from a body file, with type, labels and milestone.
gh api -X POST repos/OpenHATOS/otakrs/issues \
  -F title='…' -F body=@issue.md -f type=Task -f milestone=2 \
  -f 'labels[]=area:net' -f 'labels[]=P0'
# Verify the type stuck. REST silently drops it without push access.
gh api repos/OpenHATOS/otakrs/issues/<n> --jq '.type.name'

# Add or remove a sub-issue. An issue has one parent.
gh api -X POST repos/OpenHATOS/otakrs/issues/<parent>/sub_issues \
  -F sub_issue_id=$(gh api repos/OpenHATOS/otakrs/issues/<child> --jq .id)
gh api -X DELETE repos/OpenHATOS/otakrs/issues/<parent>/sub_issue \
  -F sub_issue_id=$(gh api repos/OpenHATOS/otakrs/issues/<child> --jq .id)

# Add or remove a dependency. <n> is blocked by <blocker>.
gh api -X POST repos/OpenHATOS/otakrs/issues/<n>/dependencies/blocked_by \
  -F issue_id=$(gh api repos/OpenHATOS/otakrs/issues/<blocker> --jq .id)
gh api -X DELETE repos/OpenHATOS/otakrs/issues/<n>/dependencies/blocked_by/<blocker_id>

# List open blockers
gh api repos/OpenHATOS/otakrs/issues/<n>/dependencies/blocked_by --jq '.[] | select(.state=="open") | .number'

# Find the project item, then set a single-select field.
ITEM=$(gh project item-list 3 --owner OpenHATOS --format json --limit 1000 \
  --jq '.items[] | select(.content.number == <n>) | .id')
[ -n "$ITEM" ] || ITEM=$(gh project item-add 3 --owner OpenHATOS \
  --url https://github.com/OpenHATOS/otakrs/issues/<n> --format json --jq .id)
gh project item-edit --project-id PVT_kwDOFcfrdM4BvgxW --id "$ITEM" \
  --field-id PVTSSF_lADOFcfrdM4BvgxWzhtgtSA --single-select-option-id 713bea6b   # Status=Ready

# Close an issue or a milestone.
gh issue close <n> -R OpenHATOS/otakrs
gh api -X PATCH repos/OpenHATOS/otakrs/milestones/1 -f state=closed
```

Use the same `gh project item-edit` form with the field ID from the table for Priority, Size and Workstream.

**Field and option IDs**

| Field | Field ID | Options |
|---|---|---|
| Status | `PVTSSF_lADOFcfrdM4BvgxWzhtgtSA` | Backlog `5ce3588f`, Ready `713bea6b`, In Progress `c9951c0f`, In Review `db42c222`, Blocked `f9cfcbea`, Done `b5a5c735` |
| Priority | `PVTSSF_lADOFcfrdM4BvgxWzhtgtT8` | P0 `785b28c3`, P1 `d639c0f7`, P2 `89be0c27` |
| Size | `PVTSSF_lADOFcfrdM4BvgxWzhtgtVw` | XS `3b749221`, S `37ac1aa9`, M `2f6945f1`, L `24530e63`, XL `4ab6bdc8` |
| Workstream | `PVTSSF_lADOFcfrdM4BvgxWzhtgtV0` | Protocol `c9f707c9`, Transport `faf46117`, PKI & Marti `f3309fa6`, Server `26128870`, Clients `14eee602`, Web `08ac1058`, Release `62e15c70`, Interop `8056b224`, Project `f0ae72fd` |

**Local checks**

| Command | Runs |
|---|---|
| `just ci` | fmt, Clippy with `-D warnings`, nextest, doctests, rustdoc, Wasm check, MSRV 1.85, API contract lint, cargo-deny |
| `just wasm` | Wasm check |
| `just api` | API contract lint |
| `just maturity` | Bessemer report |

See [CONTRIBUTING.md](https://github.com/OpenHATOS/otakrs/blob/main/CONTRIBUTING.md) for the pinned tool versions.

## 8. Rules that are easy to break

- `otak-cot` and `otak-proto` must build for `wasm32-unknown-unknown` with default features. They must not use tokio, `std::net` or `std::fs` outside tests and the `codec` feature.
- No system `protoc`. Generate code with protox.
- `unsafe_code` is forbidden. Clippy `pedantic` runs at `-D warnings` in CI.
- Inputs over 8 MiB return an error and never allocate their full length ([Standard: Framing](https://github.com/OpenHATOS/otakrs/wiki/Standard-Framing)).
- The dependency direction is `cot ← proto ← {net, client, server}`. `crates/` never depends on `apps/`.
- Register each new crate as an explicit workspace member.
- Wire format and public API changes go through the [RFC process](https://github.com/OpenHATOS/otakrs/wiki/RFC-Process). Accepted RFCs produce ADRs, and the standards pages change in the same change.
- Do not commit official TAK binaries, raw captures, credentials, real locations or restricted upstream material. Use synthetic identities on an isolated test network.
- Keep the official TAK Server lane local until [#10](https://github.com/OpenHATOS/otakrs/issues/10) establishes a permitted CI source.

## 9. Decisions that need the maintainer

| Issue | Decision |
|---|---|
| [#5](https://github.com/OpenHATOS/otakrs/issues/5) | Repeated-detail promotion rule: needs a capture or an RFC before [#45](https://github.com/OpenHATOS/otakrs/issues/45) can freeze the conversion API. |
| [#34](https://github.com/OpenHATOS/otakrs/issues/34) | Discussions are disabled, but the RFC process requires them. |
| [#35](https://github.com/OpenHATOS/otakrs/issues/35) | Project workflows and views need the project settings UI. |
| [#10](https://github.com/OpenHATOS/otakrs/issues/10) | Terms for official TAK artifacts in CI: needs a named owner. |
| [#14](https://github.com/OpenHATOS/otakrs/issues/14), [#15](https://github.com/OpenHATOS/otakrs/issues/15), [#16](https://github.com/OpenHATOS/otakrs/issues/16) | GeoChat scope, the 2525 symbol set, and the browser event schema. |
| [#36](https://github.com/OpenHATOS/otakrs/issues/36) | Branch protection, CODEOWNERS and the merge policy. Until it lands, the maintainer merges all PRs. |
| All | Releases, publishing, signing keys, ADR or RFC process changes, and any change to milestone scope, exit criteria or this page's rules. |

Never push to `main` directly.
