# Research backlog and spike plan

The M0 workspace, API descriptions and CI checks are in place. The review covered [repository 3b2dc92](https://github.com/OpenHATOS/otakrs/tree/3b2dc92) and wiki revision 8a679c1. The scaffold passed `just ci` with zero Rust tests. Local TAK Server and ATAK artifacts are available. Live behavior still needs to be captured and replayed. [M0 plan](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol) · [Characterization testing](https://github.com/OpenHATOS/otakrs/wiki/Characterization-Testing)

Start with the capture lab. The XML contract and toolchain spikes can run alongside capture setup. Conversion and negotiation decisions use the captured baseline, with independently generated vectors for cases the peer cannot produce. The first planning checkpoint calls for one synthetic position report in XML and v1, a negotiation transcript through the first application frame, and an explicit list of evidence gaps.

The current protobuf sender rule promotes the first eligible occurrence and leaves later duplicates in XML. The receiver then prefers the XML copy, which can discard the promoted occurrence. The M0 plan proposes retaining all repeated occurrences in XML. Resolve the rule with a capture or RFC before freezing the conversion API. [TAK Protocol v1](https://github.com/OpenHATOS/otakrs/wiki/Standard-TAK-Protocol-v1) · [M0 plan](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol)

The proposed stream decoder accepts pushed bytes and limits individual frames to 8 MiB. Determine a separate retained-buffer bound and how the API accepts coalesced reads across the v0-to-v1 handoff. [Framing](https://github.com/OpenHATOS/otakrs/wiki/Standard-Framing) · [Negotiation](https://github.com/OpenHATOS/otakrs/wiki/Standard-Stream-Negotiation)

For each spike, record the decision, product and version, direction, configuration, reproduction steps, fixture provenance, and intended regression assertion. Distinguish source inspection, generated vectors, product captures, and passing otakrs results. Keep restricted artifacts and raw captures local and publish only sanitized, redistributable fixtures. Record missing evidence explicitly. [Interop testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Characterization testing](https://github.com/OpenHATOS/otakrs/wiki/Characterization-Testing)

The time boxes below are estimates. Bring forward evidence collection where access or licensing takes time. Plan later implementation milestones in the order described by the roadmap. [Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap)


## M0 Core Protocol

Establish the named peer baseline, then land replay coverage with the first codec and negotiation slices. M0 sign-off includes real CI tests, bounded fuzz smoke runs and Bessemer Level 1.

[Tracking issue #21](https://github.com/OpenHATOS/otakrs/issues/21) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/1)

### Establish the TAK capture lab

**Time box** · ½–1 day

Boot the pinned local TAK Server 5.9 Release 24 and ATAK-CIV 5.9.0.4 on an isolated network with synthetic identities.

**Exit criteria**

Record exact builds, configuration, capture procedure, producing peer, and fixture redistribution status. Produce a reproducible position report or record the access blocker and an independent generator.

Evidence: [TAK capture lab](Research-TAK-Capture-Lab).

[Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Characterization Testing](https://github.com/OpenHATOS/otakrs/wiki/Characterization-Testing) · [Research TAK gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)

[Spike #3](https://github.com/OpenHATOS/otakrs/issues/3)

### Define CoT XML fidelity and timestamp boundaries

**Time box** · 1 day

Replay an observed position report and synthetic sparse fields, escaped attributes, nested CDATA, comments, and inherited namespaces. Check sub-millisecond and out-of-range timestamps.

**Exit criteria**

Document what survives byte for byte and what survives semantically. Decide rounding, range, and error behavior for values outside the common XML and protobuf range. Add fixtures and assertions before settling Event, Detail, and CotTime.

[Standard CoT XML](https://github.com/OpenHATOS/otakrs/wiki/Standard-CoT-XML) · [ADR 0001 Lossless Detail Model](https://github.com/OpenHATOS/otakrs/wiki/ADR-0001-Lossless-Detail-Model) · [Plan M0 Core Protocol](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol)

[Spike #4](https://github.com/OpenHATOS/otakrs/issues/4)

### Resolve repeated detail and protobuf field presence

**Time box** · 1 day

Compare XML and v1 encodings of the same synthetic position report. Check repeated typed candidates, typed/XML collisions, absent versus zero numerics, and unrepresentable values.

**Exit criteria**

Resolve the first-occurrence promotion rule against XML receiver precedence with a capture or RFC. Update the standard and produce an independent golden vector that demonstrates the agreed behavior.

[Standard TAK Protocol v1](https://github.com/OpenHATOS/otakrs/wiki/Standard-TAK-Protocol-v1) · [Plan M0 Core Protocol](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol) · [RFC Process](https://github.com/OpenHATOS/otakrs/wiki/RFC-Process)

[Spike #5](https://github.com/OpenHATOS/otakrs/issues/5)

### Validate stream negotiation and decoder buffering

**Time box** · 1–2 days

Capture offer, request, response, and first application frame. Replay split and coalesced reads, v0 fallback, and the switch after the final v0 response. Record observed keepalive behavior when available.

**Exit criteria**

Produce a replay transcript. Decide when the switch commits, which v0 bytes count toward the 8 MiB limit, how large reads containing multiple valid frames are accepted, maximum retained bytes, and fatal-error behavior.

[Standard Stream Negotiation](https://github.com/OpenHATOS/otakrs/wiki/Standard-Stream-Negotiation) · [Standard Framing](https://github.com/OpenHATOS/otakrs/wiki/Standard-Framing) · [Characterization Testing](https://github.com/OpenHATOS/otakrs/wiki/Characterization-Testing)

[Spike #6](https://github.com/OpenHATOS/otakrs/issues/6)

### Prove the protocol dependency and fuzz toolchain

**Time box** · ½–1 day

Prototype quick-xml/time and prost/protox with the optional codec. Verify locked Rust 1.85, default-feature Wasm, and generation without system protoc. Smoke-test the nightly fuzz setup.

**Exit criteria**

Record compatible versions and features or identify the specific constraint that needs a decision.

Evidence: [Protocol dependency and fuzz toolchain](Research-Protocol-Toolchain).

[Plan M0 Core Protocol](https://github.com/OpenHATOS/otakrs/wiki/Plan-M0-Core-Protocol) · [ADR 0002 Own Proto Definitions](https://github.com/OpenHATOS/otakrs/wiki/ADR-0002-Own-Proto-Definitions) · [Development Guide](https://github.com/OpenHATOS/otakrs/wiki/Development-Guide)

[Spike #7](https://github.com/OpenHATOS/otakrs/issues/7)

## M1 Transport and CLI

Prove peer transport and release installation before estimating the M1 implementation. Start the official-artifact CI investigation early as a separate follow-up.

[Tracking issue #22](https://github.com/OpenHATOS/otakrs/issues/22) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/2)

### Pin and exercise GoATAK transport and ATAK mesh

**Time box** · 1 day

Run a pinned GoATAK build with synthetic CoT over TCP and TLS, including negotiation and ping. Exercise ATAK mesh separately.

**Exit criteria**

Record the image digest, client versions, configuration, and observed ports and protocols. Clarify otakrs plain TCP 8087 alongside upstream UDP 8087 and stcp 8088 in the relevant docs and contracts.

[Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Standard Ports and Marti API](https://github.com/OpenHATOS/otakrs/wiki/Standard-Ports-and-Marti-API) · [Research TAK gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)

[Spike #8](https://github.com/OpenHATOS/otakrs/issues/8)

### Dry-run CLI release ownership and binstall

**Time box** · 1 day

Try a staging release handoff and install the resulting CLI artifact with binstall.

**Exit criteria**

Document ownership of versioning, tagging and release creation, supported initial channels, and the staging install result.

[ADR 0009 Release Tooling](https://github.com/OpenHATOS/otakrs/wiki/ADR-0009-Release-Tooling) · [Packaging Guide](https://github.com/OpenHATOS/otakrs/wiki/Packaging-Guide) · [Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap)

[Spike #9](https://github.com/OpenHATOS/otakrs/issues/9)

### Determine permitted CI access to official TAK artifacts

**Time box** · ½–1 day initial investigation

Identify who can confirm the terms and review how an approved registry or runner would limit access and handle retention.

**Exit criteria**

Record the approved source and controls or the exact open permission and owner. Plan official peer runs locally while access is unresolved. This investigation can start during M0 and is independent of GoATAK CI.

[Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Spec Architecture](https://github.com/OpenHATOS/otakrs/wiki/Spec-Architecture) · [Research TAK gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)

[Spike #10](https://github.com/OpenHATOS/otakrs/issues/10)

## M2 Enrollment Client

Observe a successful native enrollment and streaming handoff before fixing client response types and trust handling.

[Tracking issue #23](https://github.com/OpenHATOS/otakrs/issues/23) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/3)

### Characterize certificate enrollment and mTLS handoff

**Time box** · 1–2 days

Enroll a synthetic identity on 8446 and connect on 8089. Observe tls/config and signClient/v2 across the documented Accept variants.

**Exit criteria**

Save sanitized method, path, status, content type and representative body fixtures. Record trust inputs, chain ordering, and the mTLS result against the named server build.

Evidence: [Certificate enrollment and mTLS handoff](Research-Certificate-Enrollment).

[Standard Certificate Enrollment](https://github.com/OpenHATOS/otakrs/wiki/Standard-Certificate-Enrollment) · [Web Services](https://github.com/OpenHATOS/otakrs/wiki/Web-Services) · [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing)

[Spike #11](https://github.com/OpenHATOS/otakrs/issues/11)

## M3 Server MVP

Identify the stock-client HTTP and package behavior that defines the server MVP.

[Tracking issue #24](https://github.com/OpenHATOS/otakrs/issues/24) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/4)

### Identify Marti calls used by stock clients

**Time box** · 2 days for ATAK baseline, then separate peer runs

Capture native onboarding, reconnect, and group visibility for ATAK. Confirm iTAK and WinTAK device or installation access and run independent checks.

Current blocker: no Android device or emulator on this host; see [TAK capture lab](Research-TAK-Capture-Lab).

**Exit criteria**

Produce versioned client flow records with a minimal required endpoint set and sanitized responses for observed contract shapes. Record unavailable peers explicitly.

[Web Services](https://github.com/OpenHATOS/otakrs/wiki/Web-Services) · [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Standard Ports and Marti API](https://github.com/OpenHATOS/otakrs/wiki/Standard-Ports-and-Marti-API)

[Spike #12](https://github.com/OpenHATOS/otakrs/issues/12)

### Characterize a native data-package round trip

**Time box** · 1–2 days

Upload, query and download a synthetic package. Observe the manifest, profile keys, fileshare detail and any client-specific behavior, including the unverified enrollment preference where applicable.

**Exit criteria**

Produce redistributable package and response fixtures and document required fields and peer outcomes.

[Standard Data Packages](https://github.com/OpenHATOS/otakrs/wiki/Standard-Data-Packages) · [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Research TAK gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)

[Spike #13](https://github.com/OpenHATOS/otakrs/issues/13)

## M4 Client Engine and TUI

Settle GeoChat scope and the corresponding TUI acceptance scenarios.

[Tracking issue #25](https://github.com/OpenHATOS/otakrs/issues/25) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/5)

### Decide whether GeoChat ships with the TUI

**Time box** · 1 day

Gather representative TUI workflows and compare the live-contact acceptance case with a send/receive GeoChat case.

**Exit criteria**

Record whether GeoChat ships in M4 and the corresponding acceptance scenarios or later target.

[Spec Architecture](https://github.com/OpenHATOS/otakrs/wiki/Spec-Architecture) · [Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) · [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing)

[Spike #14](https://github.com/OpenHATOS/otakrs/issues/14)

## M5 Desktop GUI

Choose the symbol assets and define offline GUI acceptance before committing to packaging and map behavior.

[Tracking issue #26](https://github.com/OpenHATOS/otakrs/issues/26) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/6)

### Validate symbol assets and offline GUI behavior

**Time box** · 1–2 days

Evaluate MIL-STD-2525 symbol coverage, provenance and redistribution terms. Render representative units and map data in an offline Flatpak prototype.

**Exit criteria**

Document the selected symbol source, attribution, gaps and fallback behavior. Define the initial offline map acceptance case.

Evidence: [MIL-STD-2525 symbol source](Research-MIL-STD-2525-Symbols).

[Spec Architecture](https://github.com/OpenHATOS/otakrs/wiki/Spec-Architecture) · [Packaging Guide](https://github.com/OpenHATOS/otakrs/wiki/Packaging-Guide) · [Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap)

[Spike #15](https://github.com/OpenHATOS/otakrs/issues/15)

## M6 Web API and Wasm

Confirm browser interoperability and public schema commitments before freezing the browser contract.

[Tracking issue #27](https://github.com/OpenHATOS/otakrs/issues/27) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/7)

### Validate browser login, streaming and event schema

**Time box** · 2 days

Exercise OAuth and the binary /takproto/1 stream with an actual browser and the intended embedding topology. Record token errors, cookie behavior, reconnect and visibility across synthetic groups. Identify required browser targets.

**Exit criteria**

Produce a compatibility matrix and contract fixtures. Record the legacy login enablement decision and whether otak-wasm exposes a stable versioned event schema.

[ADR 0012 TAK Compatible Web Auth and Stream](https://github.com/OpenHATOS/otakrs/wiki/ADR-0012-TAK-Compatible-Web-Auth-and-Stream) · [RFC 0001 Web Client API](https://github.com/OpenHATOS/otakrs/wiki/RFC-0001-Web-Client-API) · [Web Services](https://github.com/OpenHATOS/otakrs/wiki/Web-Services)

[Spike #16](https://github.com/OpenHATOS/otakrs/issues/16)

## M7 Distribution and Release Automation

Confirm the release publishing and verification process with staging artifacts.

[Tracking issue #28](https://github.com/OpenHATOS/otakrs/issues/28) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/8)

### Dry-run signed distribution and deployment

**Time box** · 1–2 days for the first staging run

Identify publication and signing owners and the supported deployment targets. Stage representative artifacts and dry-run publishing and installation.

**Exit criteria**

Record the staging matrix, results, and gaps for signing, smoke tests, checksums, SBOMs and provenance.

[Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) · [Packaging Guide](https://github.com/OpenHATOS/otakrs/wiki/Packaging-Guide) · [ADR 0009 Release Tooling](https://github.com/OpenHATOS/otakrs/wiki/ADR-0009-Release-Tooling)

[Spike #17](https://github.com/OpenHATOS/otakrs/issues/17)

## M8 Missions, Identity and Storage

Gather minimum mission, identity and storage scenarios before estimating those workstreams.

[Tracking issue #29](https://github.com/OpenHATOS/otakrs/issues/29) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/9)

### Define the minimum mission sync scenario

**Time box** · 1 day

Observe one stock ATAK mission sync flow with synthetic data and identify endpoint calls, state transitions, and required persistence.

**Exit criteria**

Record a versioned transcript and the minimum interoperability acceptance scenario for planning.

[Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) · [Web Services](https://github.com/OpenHATOS/otakrs/wiki/Web-Services) · [Reference TAK Server 5.9 Endpoints](https://github.com/OpenHATOS/otakrs/wiki/Reference-TAK-Server-5.9-Endpoints)

[Spike #18](https://github.com/OpenHATOS/otakrs/issues/18)

### Scope identity, groups and PostgreSQL acceptance

**Time box** · 1–2 days

Gather LDAP and OIDC group mapping examples and identify the PostgreSQL behaviors requiring parity with the default SQLite deployment.

**Exit criteria**

Document representative group mappings and persistence cases, an acceptance matrix, and unresolved deployment assumptions.

[Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) · [ADR 0006 Storage SQLite Default Postgres Optional](https://github.com/OpenHATOS/otakrs/wiki/ADR-0006-Storage-SQLite-Default-Postgres-Optional) · [Research TAK gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)

[Spike #19](https://github.com/OpenHATOS/otakrs/issues/19)

## M9 Federation

Characterize federation with the official TAK Server before estimating the federation workstreams.

[Tracker issue #126](https://github.com/OpenHATOS/otakrs/issues/126) · [GitHub milestone](https://github.com/OpenHATOS/otakrs/milestone/10)

### Characterize the minimum federation flows

**Time box** · 1–2 days per protocol

Record one synthetic exchange for federation v1 and one for v2 with the pinned official peer and record the configuration for each.

**Exit criteria**

Produce separate scenario records and identify what remains unknown about trust configuration, routing and compatibility.

[Roadmap](https://github.com/OpenHATOS/otakrs/wiki/Roadmap) · [Interop Testing](https://github.com/OpenHATOS/otakrs/wiki/Interop-Testing) · [Research TAK gov Artifacts](https://github.com/OpenHATOS/otakrs/wiki/Research-TAK-gov-Artifacts)

[Spike #20](https://github.com/OpenHATOS/otakrs/issues/20)

## M10–M12 parity evidence

Compare WinTAK-CIV 5.9.0.139 and the Iced GUI against both TAK Server 5.9 RELEASE-24 and otak-server. Start with the clean WinTAK profile in [#132](https://github.com/OpenHATOS/otakrs/issues/132). M10 and M11 can proceed independently as prerequisites land. M12 sign-off depends on both. Report core workflows separately from optional plugins; equivalent behavior does not imply binary compatibility.

- **M10 · [#129](https://github.com/OpenHATOS/otakrs/issues/129):** Verify core Iced workflows on Windows and Linux, including offline maps, accessibility and native exchange with WinTAK. Record results in [#170](https://github.com/OpenHATOS/otakrs/issues/170).
- **M11 · [#130](https://github.com/OpenHATOS/otakrs/issues/130):** Compare routing, permissions, administration, profiles, missions, history, WebTAK, federation and recovery with TAK Server 5.9. Record results in [#171](https://github.com/OpenHATOS/otakrs/issues/171).
- **M12 · [#131](https://github.com/OpenHATOS/otakrs/issues/131):** Publish the four client/server pairings and separate results for all 18 optional WinTAK packages. Keep failures and untested cases open. Record results in [#172](https://github.com/OpenHATOS/otakrs/issues/172).

Keep licensed downloads local in `tak-gov/`. Publish only sanitized, redistributable evidence. See [Interop Testing](Interop-Testing) and [ADR-0013](ADR-0013-Iced-Rust-GUIs).
