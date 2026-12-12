# Characterization Testing

Capture observable behavior from named TAK products and replay it against otakrs. An observation documents what a particular version did. The [Standards](Standards) pages define which behaviors otakrs commits to support. If observations conflict with each other or with a standard, record the difference and resolve it through the [RFC process](RFC-Process). Give intentional deviations their own tests. [Michael Feathers on characterization testing](https://www.infoq.com/podcasts/working-effectively-legacy-code/)

The Rust rewrite of GNU coreutils provides a precedent. uutils runs the GNU test suite and tracks compatibility over time. For otakrs, track results by scenario, peer version and direction of exchange. [uutils compatibility testing](https://uutils.org/coreutils/docs/CONTRIBUTING.html#improving-the-gnu-compatibility)

## M0 baseline

- [ ] Collect a synthetic CoT position report observed as XML and as TAK Protocol v1 from ATAK-CIV 5.9.0.4. Record which product produced each representation if different peers are used.
- [x] Record a TAK Server 5.9 negotiation transcript with the version offer, client request, server response and first application frame after the switch. Captured 2026-12-12 from 5.9 RELEASE-24 and replayed by `crates/otak-proto/tests/characterization.rs`; fixtures in `testdata/proto/`.
- [x] Add offline replay cases at the public APIs as the smallest codec and negotiation slices land. Use `crates/otak-cot/tests/characterization.rs` and `crates/otak-proto/tests/characterization.rs` with shared files in `testdata/cot/` and `testdata/proto/`. Run them through the existing `just ci` workflow. Remove nextest's empty-suite allowance with the first real tests. [Nextest test selection](https://nexte.st/docs/selecting/) · [Repository justfile](https://github.com/OpenHATOS/otakrs/blob/main/justfile)
- [ ] Extend coverage to sparse XML, timestamp forms, unknown detail with CDATA, repeated typed detail and data arriving across the version switch. Resolve the repeated-detail sender policy with product evidence or an RFC. Land the resulting rule and replay test together. [M0 plan](Plan-M0-Core-Protocol) · [TAK Protocol v1](Standard-TAK-Protocol-v1)

## Fixtures and assertions

For each case, record the ID, milestone, peer and exact version, direction, input, observed result, capture procedure, evidence type and assertion. Use synthetic identities and test data. Store only redistributable fixtures in Git. If a source capture must stay local, record the relationship between the observation and any redistributable synthetic equivalent. Label generated vectors as generated. [Interop evidence and capture policy](Interop-Testing)

- **Wire bytes.** Compare framing bytes, declared lengths and XML substrings whose fidelity the contract requires. Retain full frame fixtures where the transport envelope matters.
- **Message content.** Compare decoded fields, required field presence and meaningful ordering. Verify outbound bytes with an independent decoder or live peer. Protobuf serialization order may vary between implementations. [Protocol Buffers encoding guide](https://protobuf.dev/programming-guides/encoding/#field-order)
- **State transitions.** Replay multi-message exchanges in order and assert the response and protocol state at each step. Use fixed inputs for volatile values where possible. Document any fields ignored in comparisons.
- **Diagnostics.** A failure identifies the case, peer version, direction and first meaningful difference. Start with Rust assertions. If larger structured transcripts need snapshot diffs, use reviewed Insta snapshots and keep CI in read-only mode. [Insta snapshot updates](https://insta.rs/docs/advanced/#controlling-snapshot-updating)
- **Additional coverage.** Use property tests for arbitrary chunk boundaries and separate conformance tests for limits and error handling. Save minimized failures as regressions. [Proptest failure persistence](https://github.com/proptest-rs/proptest/blob/main/book/src/proptest/getting-started.md)

## Live comparison and sign-off

Expand the [interop matrix](Interop-Testing#milestone-matrix) as interfaces ship. M1 exercises the same CLI stream scenarios against a pinned GoATAK build and verifies ATAK mesh separately. M2 and M3 cover Marti, enrollment and data-package outcomes, with separate result records for ATAK, iTAK and WinTAK. M6 covers browser login and `/takproto/1`. Run state-changing scenarios against fresh isolated fixtures. Keep the official-server lane local until a permitted CI source is available.

At milestone sign-off, link a passing replay test for every reproducible compatibility claim and a live result for each named peer scenario. For device-only checks, record the repeatable procedure and result. Include the otakrs commit and peer version. Review baseline changes as compatibility decisions, with evidence for the new expectation and a rationale for any intentional deviation.
