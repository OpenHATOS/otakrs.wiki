# Plan: M0 Core Protocol

*Status:* Codecs, framing and negotiation implemented · *Date:* 2026-12-12 · Milestone: [Roadmap](Roadmap)

**Goal:** Implement two Wasm-compatible, sans-IO protocol libraries. Verify the supported CoT and TAK Protocol v1 cases against the golden vectors and evidence recorded in [Interop Testing](Interop-Testing).

**Architecture:** `otak-cot` holds an `Event` model whose `<detail>` is an ordered list of raw elements (lossless), with typed accessors. `otak-proto` generates prost types from hand-written `.proto` files through `protox`. It converts `Event` ↔ `TakMessage` using the typed-detail rules in protocol.txt. It also provides sans-IO framers (mesh, stream v0, stream v1) and a negotiation state machine.

**Tech Stack:** Rust 2024 (MSRV 1.85), quick-xml, time (rfc3339), thiserror, prost, prost-build, protox, bytes, proptest. tokio-util is optional, behind the `codec` feature.

**Spec:** [Spec-Architecture](Spec-Architecture). Wire rules: [Standards](Standards). Decisions: [ADR-0001](ADR-0001-Lossless-Detail-Model), [ADR-0002](ADR-0002-Own-Proto-Definitions), [ADR-0003](ADR-0003-Sans-IO-Protocol-Core)

## Global Constraints
- Edition 2024, `rust-version = "1.85"`, license `MIT`, all crates are named `otak-*`.
- `otak-cot` and `otak-proto` must pass `cargo check --target wasm32-unknown-unknown` with default features. These crates must not use tokio, std::net or std::fs outside tests and the `codec` feature.
- No system `protoc`. Code generation uses `protox`.
- Unknown-value sentinel: `9999999.0` for `hae`, `ce` and `le`.
- Protobuf times are `u64` milliseconds since the Unix epoch. XML times are RFC 3339 UTC, written with exactly 3 fractional digits and `Z`.
- Default max frame / max XML event size: `8 * 1024 * 1024` bytes (`MAX_FRAME_LEN`). Inputs over this size return an error and never allocate their full length.
- Workspace lints: `unsafe_code = "forbid"` and Clippy `all` and `pedantic` at warn. CI runs with `-D warnings`.
- Select compatible dependency ranges with resolver 3. Review and commit `Cargo.lock` changes, then verify the locked graph with `just msrv` and `just wasm`.

## Review Focus
1. **Oversized or hostile length prefix** (`BF FF FF FF FF 0F …`). The v1 decoder must return `FrameError::TooLarge` without allocating. Tested in Task 7.
2. **Frames split across reads**: one byte at a time, or a varint split in the middle. The decoder must buffer and still yield whole messages. Tested in Task 7.
3. **v0 XML stream quirks**: an XML declaration, a BOM, whitespace or newlines between events, and `</event>` inside a `<remarks>` CDATA. The splitter must yield correct events. Tested in Task 7.
4. **Sparse ATAK events**: `ce`, `le` or `hae` missing, a timestamp without milliseconds, a `+00:00` offset, an empty `<detail/>`, or no `<detail>`. Parsing must succeed and fill sentinels. Tested in Task 3.
5. **Detail elements that look typed but are not**: `<contact>` with an extra attribute, `<status battery="abc">`, `<__group>` with children, or repeated `<contact>` elements. Check XML fallback and verify repeated names against RFC-0002 in Task 6.

---

### Task 1: Workspace scaffold and CI

- [x] Scaffold the explicit workspace members `crates/otak-cot` and `crates/otak-proto` with inherited package metadata and lints. Commit the lockfile and pin the development toolchain separately from MSRV.
- [x] Add repository contribution and security policy files, a `justfile`, locked Node validators, cargo-deny and grouped dependency updates.
- [x] Add CI for formatting, Clippy, nextest, doctests, rustdoc, Rust 1.85.0, default-feature Wasm and contract validation. Run Bessemer Level 1 in report mode.
- [x] Run `just ci` against the scaffold. The Rust test binaries contain zero tests at this stage.

---

### First protocol slice: capture and replay upstream behavior

Follow the [Characterization Testing baseline](Characterization-Testing#m0-baseline) before freezing the first codec and negotiation APIs. Capture the reference scenarios first, then add the replay tests with the implementation slices in Tasks 2–8.

### Task 2: `otak-cot` model and time handling

**Files:**
- Create: `crates/otak-cot/src/{event.rs,detail.rs,time.rs,error.rs}`
- Test: inline `#[cfg(test)]` modules

**Interfaces:**
- Produces:
  - `pub struct Event { pub version: String /* "2.0" */, pub uid: String, pub cot_type: String, pub how: String, pub time: CotTime, pub start: CotTime, pub stale: CotTime, pub access: Option<String>, pub qos: Option<String>, pub opex: Option<String>, pub caveat: Option<String>, pub releaseable_to: Option<String>, pub point: Point, pub detail: Detail }`. The XML attribute names are `caveat` and `releaseableTo`.
  - `pub struct Point { pub lat: f64, pub lon: f64, pub hae: f64, pub ce: f64, pub le: f64 }`, `pub const UNKNOWN: f64 = 9_999_999.0;`, `pub fn is_unknown(v: f64) -> bool` (true for `v >= 999_999.0`, because upstream protobuf comments use 6 nines and ATAK XML uses 7), and `impl Default for Point` (0, 0, UNKNOWN×3). Values are stored as received and never normalised.
  - `pub struct CotTime(i64 /* unix ms */)` with `from_unix_ms(i64)`, `unix_ms() -> i64`, `now()` (non-wasm only; wasm takes the time from the caller), `parse(&str) -> Result<CotTime, CotError>`, `impl Display` (RFC 3339, 3 fractional digits, `Z`)
  - `pub struct Detail { pub elements: Vec<Element> }` and `pub struct Element { pub name: String, pub attrs: Vec<(String, String)>, pub inner_xml: String }`. Attribute values are stored **unescaped**, and `inner_xml` is stored **verbatim**.
  - `Detail::get(&self, name) -> Option<&Element>`, `Detail::contact() -> Option<Contact>`, `group() -> Option<Group>`, `status() -> Option<Status>`, `takv() -> Option<Takv>`, `track() -> Option<Track>`, `precision_location() -> Option<PrecisionLocation>`, and `Detail::upsert(Element)`. The typed structs mirror [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1) with `Option<String>`/`Option<f64>`/`Option<u32>` fields. The group element name is `__group`.
  - `Event::builder(uid, cot_type) -> EventBuilder`, with `.point(..)`, `.how(..)`, `.stale_after(ms)`, `.time(CotTime)` and `.build()`. Defaults: how `"m-g"`, stale = time + 5 min.
  - `pub enum CotError { Xml(String), MissingAttr(&'static str), BadNumber{attr:&'static str,value:String}, BadTime(String), TooLarge }`

- [x] **Step 1: Failing tests**
```rust
#[test] fn time_parses_ms_z() { assert_eq!(CotTime::parse("2026-12-11T17:00:00.000Z").unwrap().unix_ms(), 1_797_008_400_000); }
#[test] fn time_parses_no_fraction() { assert_eq!(CotTime::parse("2026-12-11T17:00:00Z").unwrap().unix_ms(), 1_797_008_400_000); }
#[test] fn time_parses_offset() { assert_eq!(CotTime::parse("2026-12-11T17:00:00+00:00").unwrap().unix_ms(), 1_797_008_400_000); }
#[test] fn time_displays_3_digits() { assert_eq!(CotTime::from_unix_ms(1_797_008_400_123).to_string(), "2026-12-11T17:00:00.123Z"); }
#[test] fn point_default_unknowns() { let p = Point::default(); assert_eq!((p.hae, p.ce, p.le), (UNKNOWN, UNKNOWN, UNKNOWN)); }
#[test] fn contact_accessor() { /* Detail with Element{name:"contact",attrs:[("callsign","ALPHA-1"),("endpoint","*:-1:stcp")]} → contact().callsign == Some("ALPHA-1") */ }
```
  Check the epoch constant with `date -ud 2026-12-11T17:00:00Z +%s` (and append `000`).
- [x] **Step 2:** Run `cargo test -p otak-cot`. Expected: FAIL (does not compile).
- [x] **Step 3:** Implement. Use `time::OffsetDateTime` with `Rfc3339` for parsing and a manual format for output.
- [x] **Step 4:** Run `cargo test -p otak-cot`. Expected: PASS.
- [x] **Step 5:** Commit `feat(cot): event model, detail elements, CoT time`.

---

### Task 3: `otak-cot` XML parse

**Files:**
- Create: `crates/otak-cot/src/xml/{mod.rs,read.rs}`, `testdata/cot/*.xml` (at the workspace root, shared with `otak-proto`)
- Test: `crates/otak-cot/tests/parse.rs`

**Interfaces:**
- Consumes: Task 2 types.
- Produces: `pub fn Event::from_xml(input: &str) -> Result<Event, CotError>` and `impl FromStr for Event`. The parser accepts a leading BOM, an XML declaration and leading or trailing whitespace. `<point>` is required. Missing `ce`, `le` or `hae` default to `UNKNOWN`. A missing or empty `<detail>` gives an empty `Detail`. Inputs longer than `MAX_EVENT_LEN = 8 * 1024 * 1024` give `CotError::TooLarge`.

- [x] **Step 1: Failing tests**, using fixtures `testdata/cot/atak_sa.xml` (the example on [Standard-CoT-XML](Standard-CoT-XML)), `sparse.xml` (no ce/le/hae, no millis, `<detail/>`), `plugin_detail.xml` (nested unknown elements, an `&amp;` attribute, a CDATA `<remarks>` that contains `</event>`) and `geochat.xml` (`b-t-f` with `__chat`, `link` and `remarks`):
```rust
#[test] fn parses_atak_sa() { let e = load("atak_sa.xml"); assert_eq!(e.uid, "ANDROID-35482910482910"); assert_eq!(e.cot_type, "a-f-G-U-C"); assert_eq!(e.point.lat, 32.840695); assert_eq!(e.detail.contact().unwrap().callsign.as_deref(), Some("ALPHA-1")); assert_eq!(e.detail.group().unwrap().name.as_deref(), Some("Cyan")); assert_eq!(e.detail.status().unwrap().battery, Some(88)); }
#[test] fn parses_sparse() { let e = load("sparse.xml"); assert_eq!(e.point.ce, UNKNOWN); assert!(e.detail.elements.is_empty()); }
#[test] fn keeps_unknown_detail_verbatim() { let e = load("plugin_detail.xml"); let r = e.detail.get("remarks").unwrap(); assert!(r.inner_xml.contains("<![CDATA[")); assert!(r.inner_xml.contains("</event>")); }
#[test] fn unescapes_attrs() { /* attr value "A&amp;B" in the file → "A&B" in the model */ }
#[test] fn rejects_missing_point() { assert!(matches!(Event::from_xml(NO_POINT), Err(CotError::MissingAttr("point")))); }
#[test] fn rejects_oversize() { assert!(matches!(Event::from_xml(&"x".repeat(MAX_EVENT_LEN + 1)), Err(CotError::TooLarge))); }
```
- [x] **Step 2:** Run `cargo test -p otak-cot --test parse`. Expected: FAIL.
- [x] **Step 3:** Implement with `quick_xml::Reader`. For each direct child of `<detail>`, record its attributes and take its inner XML as the exact byte slice between the start and end tags (use `Reader::read_to_end` span positions). Do not rebuild the inner XML from events.
- [x] **Step 4:** Run the tests. Expected: PASS.
- [x] **Step 5:** Commit `feat(cot): lossless CoT XML parser`.

---

### Task 4: `otak-cot` XML serialize + round-trip property

**Files:**
- Create: `crates/otak-cot/src/xml/write.rs`
- Test: `crates/otak-cot/tests/roundtrip.rs`

**Interfaces:**
- Produces: `Event::to_xml(&self) -> String`. The output has no XML declaration. Attribute order is `version uid type time start stale how [access qos opex caveat releaseableTo]`, then point `lat lon hae ce le`. Floats use Rust's shortest round-trip `Display`, so `9999999.0` prints as `9999999`. An element with an empty `inner_xml` is written self-closing. Attribute values are escaped (`& < > "`).
- Produces: `pub fn arb_event() -> impl Strategy<Value = Event>` behind feature `proptest` (`otak-cot/proptest`), for reuse by `otak-proto`.

- [x] **Step 1: Failing tests**
```rust
#[test] fn roundtrip_fixtures() { for f in ALL_FIXTURES { let e = load(f); assert_eq!(Event::from_xml(&e.to_xml()).unwrap(), e, "{f}"); } }
#[test] fn sentinel_format() { assert!(Event::builder("u","a-f-G").build().to_xml().contains(r#"hae="9999999""#)); }
proptest! { #[test] fn roundtrip_arbitrary(e in arb_event()) { prop_assert_eq!(Event::from_xml(&e.to_xml()).unwrap(), e); } }
```
  `arb_event` generates lat in [-90, 90], lon in [-180, 180], unicode callsigns, attribute values with `&<>"'`, and 0–4 unknown elements whose `inner_xml` is either empty or a well-formed `<x a="1"/>` fragment.
- [x] **Step 2:** Run `cargo test -p otak-cot --features proptest`. Expected: FAIL.
- [x] **Step 3:** Implement with `quick_xml::Writer`. Write `inner_xml` raw.
- [x] **Step 4:** Run the tests. Expected: PASS (proptest 256 cases).
- [x] **Step 5:** Commit `feat(cot): XML writer with round-trip property tests`.

---

### Task 5: `otak-cot` type taxonomy

**Files:**
- Create: `crates/otak-cot/src/cot_type.rs`
- Test: inline

**Interfaces:**
- Produces: `pub struct CotType<'a>(&'a str)` with `atom() -> bool` (`a-`), `affiliation() -> Option<Affiliation>` (`p f n u a s h j k o x`), `dimension() -> Option<Dimension>` (`P A G S U X F`), `function() -> &str` (the rest after dimension), and `is_ping()` (`t-x-c-t`). `pub enum Affiliation { Pending, Unknown, AssumedFriend, Friend, Neutral, Suspect, Hostile, Joker, Faker, None, Other }` and `pub enum Dimension { Space, Air, Ground, Surface, Subsurface, Other, Sof }`.

- [x] **Step 1: Failing tests:** `CotType("a-f-G-U-C").affiliation() == Some(Friend)`, `.dimension() == Some(Ground)`, `.function() == "U-C"`; `CotType("a-h-A").affiliation() == Some(Hostile)`; `CotType("b-t-f").atom() == false`; `CotType("t-x-c-t").is_ping()`.
- [x] **Step 2:** Run the tests. Expected: FAIL. **Step 3:** Implement. **Step 4:** Run the tests. Expected: PASS.
- [x] **Step 5:** Commit `feat(cot): MIL-STD-2525 type taxonomy helpers`.

---

### Task 6: `otak-proto` protobuf types and Event ↔ TakMessage

**Files:**
- Create: `crates/otak-proto/proto/{takmessage,takcontrol,cotevent,detail,contact,group,precisionlocation,status,takv,track}.proto` (package `atakmap.commoncommo.protobuf.v1`, fields exactly as in [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1), written by us, MIT header). This includes `TakMessage.submissionTime=3`/`creationTime=4` and `CotEvent.caveat=16`/`releaseableTo=17`. `TakControl` has **no** `contactUid`. These were verified against TAK Server 5.9.
- Create: `crates/otak-proto/build.rs`, `crates/otak-proto/src/{lib.rs,pb.rs,convert.rs,error.rs}`
- Test: `crates/otak-proto/tests/convert.rs`, `testdata/proto/*.bin` + `*.xml` pairs

**Interfaces:**
- Consumes: `otak_cot::{Event, Detail, Element, CotTime}`.
- Produces: `pub mod pb` (prost types, re-exported). `pub fn to_tak_message(e: &Event) -> Result<pb::TakMessage, ProtoError>`, `pub fn from_tak_message(m: &pb::TakMessage) -> Result<Event, ProtoError>` (`ProtoError::NoCotEvent` when `cot_event` is `None`), `pub fn encode_event(e: &Event) -> Result<Vec<u8>, ProtoError>` and `pub fn decode_event(bytes: &[u8]) -> Result<Event, ProtoError>`.
- Rule (from protocol.txt) for typed promotion during `to_tak_message`. A **unique** element named `contact`, `__group`, `precisionlocation`, `status`, `takv` or `track` goes to its typed field only if all of these hold:
  - its `inner_xml` is empty,
  - every attribute name is in that message's schema,
  - every numeric attribute parses (`battery` as u32; `speed` and `course` as f64) and re-formats to the identical string.
  [RFC-0002](RFC-0002-Lossless-Detail-Promotion) requires lossless reconstruction including attribute presence. The accepted sender policy keeps all occurrences of a repeated name in `xmlDetail` in source order. It avoids a mixed typed/XML representation that triggers the receiver’s XML precedence rule. Record the resulting rule in [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1) and freeze it with a golden vector. When converting back, typed fields are emitted first (in the field order of [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1)), then the `xmlDetail` elements. An empty string field in a typed message means that the attribute is absent.
- Time conversion is fallible in both directions. Reject negative signed milliseconds on v1 encode. Reject unsigned values beyond the model’s signed range on decode, and reject values outside the supported RFC 3339 output range before constructing a CoT event. Test epoch, pre-epoch XML, normal timestamps and both out-of-range cases. Propagate conversion errors from the v1 mesh, stream and optional codec encoders.

- [x] **Step 1: Failing tests**
```rust
#[test] fn sa_promotes_typed() { let m = to_tak_message(&load_xml("atak_sa.xml")).unwrap(); let d = m.cot_event.unwrap().detail.unwrap(); assert_eq!(d.contact.unwrap().callsign, "ALPHA-1"); assert_eq!(d.status.unwrap().battery, 88); assert!(d.xml_detail.is_empty()); }
#[test] fn extra_attr_stays_xml() { /* <contact callsign="A" phone="555"/> → d.contact.is_none() && d.xml_detail.contains("phone=\"555\"") */ }
#[test] fn bad_number_stays_xml() { /* <status battery="abc"/> → status None, in xml_detail */ }
#[test] fn group_with_children_stays_xml() { /* <__group name="Cyan"><x/></__group> */ }
#[test] fn duplicate_contact_policy() { /* test the sender behavior approved by the capture or RFC */ }
#[test] fn receiver_prefers_xml_detail() { /* decode a TakMessage with typed contact{callsign:"A"} AND xml_detail "<contact callsign=\"B\"/>" → event has exactly one <contact>, callsign "B" (upstream detail.proto rule) */ }
#[test] fn caveat_releaseable_roundtrip() { /* <event caveat="FOUO" releaseableTo="USA"> → proto fields 16/17 → back to identical attrs */ }
#[test] fn times_are_ms() { let ev = to_tak_message(&load_xml("atak_sa.xml")).unwrap().cot_event.unwrap(); assert_eq!(ev.send_time, 1_797_008_400_000); assert_eq!(ev.stale_time, 1_797_008_700_000); }
#[test] fn golden_bytes_decode() { for (bin, xml) in GOLDEN { assert_eq!(decode_event(bin).unwrap(), load_xml(xml)); } }
proptest! { #[test] fn proto_roundtrip(e in arb_event()) { prop_assert_eq!(decode_event(&encode_event(&e).unwrap()).unwrap().semantic(), e.semantic()); } }
```
  `Event::semantic()` (add it to `otak-cot` in this task) returns a copy whose detail elements are sorted with the typed elements first, in the order above. Scope the property to representable timestamps and detail values. Assert the order of the XML fallback and the documented precedence rule separately. Protobuf conversion may normalize the placement and representation of promoted detail elements. Golden `.bin` files: create them once from a real ATAK-CIV mesh capture (`tcpdump -i any udp port 6969 -w`, strip the 3-byte header). Until a capture exists, use bytes produced by the Python `takproto` package as the reference, and say so in `testdata/proto/README.md`.
- [x] **Step 2:** Run `cargo test -p otak-proto`. Expected: FAIL.
- [x] **Step 3:** In `build.rs`, call `protox::compile(["proto/takmessage.proto"], ["proto"])`, then pass the result to `prost_build::Config::new().compile_fds(..)`. Implement `convert.rs` following the rule above.
- [x] **Step 4:** Run the tests. Expected: PASS. Also run the wasm check from Task 1. Expected: PASS.
- [x] **Step 5:** Commit `feat(proto): TAK Protocol v1 messages and lossless CoT conversion`.

---

### Task 7: `otak-proto` framing (mesh, stream v0, stream v1)

**Files:**
- Create: `crates/otak-proto/src/frame/{mod.rs,mesh.rs,stream_v0.rs,stream_v1.rs}`, `crates/otak-proto/src/codec.rs` (feature `codec`)
- Test: `crates/otak-proto/tests/frame.rs`

**Interfaces:**
- Produces:
  - `pub const MAX_FRAME_LEN: usize = 8 * 1024 * 1024;`
  - `pub enum Payload { Xml(Event), Proto(Event) }`, with `Payload::event(&self) -> &Event` and `Payload::into_event(self) -> Event`
  - `pub fn mesh_encode(e: &Event, version: ProtocolVersion) -> Result<Vec<u8>, FrameError>` and `pub fn mesh_decode(datagram: &[u8]) -> Result<Payload, FrameError>`. Accepts `BF 00 BF`, `BF 01 BF`, and bare XML that starts with `<` (after an optional BOM or whitespace).
  - `pub enum ProtocolVersion { V0, V1 }`
  - `pub struct StreamDecoder` with `new(version)`, `set_version(&mut self, ProtocolVersion)` (keeps buffered bytes), `push(&mut self, bytes: &[u8])` and `next(&mut self) -> Option<Result<Payload, FrameError>>`. Also `pub fn stream_encode(e: &Event, v: ProtocolVersion) -> Result<Vec<u8>, FrameError>` (v0 is `to_xml()` + `\n`, v1 is `BF varint(len) TakMessage`).
  - `pub enum FrameError { TooLarge(usize), BadMagic(u8), BadVarint, Cot(CotError), Proto(ProtoError) }`
  - Feature `codec`: `pub struct TakCodec(StreamDecoder)` implementing `tokio_util::codec::{Decoder<Item=Payload>, Encoder<&Event>}`, plus `TakCodec::set_version`.
- v0 splitter algorithm: scan for `</event>` while tracking whether the scan is inside `<![CDATA[ … ]]>` or `<!-- … -->`. Skip any BOM, whitespace or `<?xml …?>` before `<event`. If the buffer reaches `MAX_FRAME_LEN` without a close tag, return `TooLarge` and clear the buffer.

- [x] **Step 1: Failing tests**
```rust
#[test] fn mesh_v1_roundtrip() { let b = mesh_encode(&sa(), V1).unwrap(); assert_eq!(&b[..3], &[0xBF,0x01,0xBF]); assert_eq!(mesh_decode(&b).unwrap().into_event(), sa().semantic()); }
#[test] fn mesh_bare_xml() { assert!(matches!(mesh_decode(SA_XML.as_bytes()).unwrap(), Payload::Xml(_))); }
#[test] fn v1_split_bytewise() { let mut d = StreamDecoder::new(V1); let mut out = vec![]; for b in [stream_encode(&sa(),V1).unwrap(), stream_encode(&chat(),V1).unwrap()].concat() { d.push(&[b]); while let Some(p) = d.next() { out.push(p.unwrap()); } } assert_eq!(out.len(), 2); }
#[test] fn v1_rejects_huge_prefix() { let mut d = StreamDecoder::new(V1); d.push(&[0xBF,0xFF,0xFF,0xFF,0xFF,0x0F]); assert!(matches!(d.next(), Some(Err(FrameError::TooLarge(_))))); }
#[test] fn v1_bad_magic() { let mut d = StreamDecoder::new(V1); d.push(&[0x00,0x01]); assert!(matches!(d.next(), Some(Err(FrameError::BadMagic(0x00))))); }
#[test] fn v0_multiple_with_decl_and_ws() { /* "<?xml …?>\n<event…/event>\n\n<event…/event>" → 2 events */ }
#[test] fn v0_cdata_close_tag_not_split() { /* plugin_detail.xml (remarks CDATA contains </event>) → exactly 1 event equal to fixture */ }
#[test] fn v0_unterminated_too_large() { /* push "<event " + MAX_FRAME_LEN bytes → Err(TooLarge) */ }
#[test] fn switch_version_mid_buffer() { /* v0 takp-r event followed immediately by a v1 frame in ONE push; next() → Xml, set_version(V1), next() → Proto */ }
```
- [x] **Boundary tests:** Exercise arbitrary chunk partitions and multiple coalesced frames, exact-limit and one-over-limit frames, and bounded retained bytes for oversized input. Specify how callers drain frames and resubmit unused input before freezing the public decoder API. Verify a v0-to-v1 switch with unread bytes retained.
- [x] **Step 2:** Run `cargo test -p otak-proto --test frame`. Expected: FAIL.
- [x] **Step 3:** Implement. Use `prost::encoding::decode_varint` on a `&[u8]` peek. Treat an incomplete varint as "need more bytes", but a varint longer than 10 bytes as `BadVarint`.
- [x] **Step 4:** Run `cargo test -p otak-proto --all-features`. Expected: PASS.
- [x] **Step 5:** Commit `feat(proto): mesh and stream framing with bounded buffering`.

---

### Task 8: `otak-proto` sans-IO negotiation and control messages

**Files:**
- Create: `crates/otak-proto/src/control.rs`, `crates/otak-proto/src/negotiate.rs`
- Test: `crates/otak-proto/tests/negotiate.rs`

**Interfaces:**
- Consumes: `Event`, `ProtocolVersion`, `stream_encode`.
- Produces (`control.rs`, builders take `now: CotTime` so that they work on wasm):
  - `takp_v(server_uid, supported: &[u32], now) -> Event`, `takp_q(version: u32, now) -> Event`, `takp_r(ok: bool, now) -> Event`, `ping(client_uid, now) -> Event` (uid `"{client_uid}-ping"`, type `t-x-c-t`, how `h-g-i-g-o`), `pong(now) -> Event` (`t-x-c-t-r`)
  - `pub enum Control { VersionOffer(Vec<u32>), Request(u32), Response(bool), Ping, Pong }` and `pub fn classify(e: &Event) -> Option<Control>`. Detail parsing follows [Standard-Stream-Negotiation](Standard-Stream-Negotiation).
- Produces (`negotiate.rs`):
  - `pub struct ClientNegotiator`: `new(preferred: ProtocolVersion)`, `on_event(&mut self, e: &Event, now) -> NegotiationStep`, `version() -> ProtocolVersion`
  - `pub struct ServerNegotiator`: `new(supported: &[u32], server_uid)`, `greeting(now) -> Event` (the takp-v sent on connect), `on_event(&mut self, e: &Event, now) -> NegotiationStep`, `version()`
  - `pub enum NegotiationStep { Pass /* not a control msg; deliver to app */, Send(Event), SendThenSwitch(Event, ProtocolVersion), Switch(ProtocolVersion), Consumed }`
- Behaviour:
  - Client: a takp-v that offers 1, when the client prefers V1, gives `Send(takp_q(1))`. A takp-r with `true` gives `Switch(V1)`. A takp-r with `false` gives `Consumed` and the client stays on V0. A second takp-v gives `Consumed`.
  - Server: a takp-q for a supported version gives `SendThenSwitch(takp_r(true), V1)`. A takp-q for an unsupported version gives `Send(takp_r(false))`. A ping gives `Send(pong)`.
  - Neither side switches before the takp-r bytes have been written. The caller writes the response in v0 and then calls `set_version`.

- [x] **Step 1: Failing tests:** client and server negotiators connected in memory through `StreamDecoder` and `stream_encode` must end on V1 within one handshake. Also test a server that supports only `[0]`: the client stays on V0. Also test that a non-control SA event gives `Pass` on both sides. Also test that `classify(&takp_q(1, t))` gives `Some(Request(1))`. Also a fixture `testdata/cot/takp_v_takserver.xml` (exact XML from TAK Server 5.x; take it from a capture or from protocol.txt) must classify as `VersionOffer(vec![1])`.
- [x] **Step 2:** Run the tests. Expected: FAIL. **Step 3:** Implement. **Step 4:** Run `cargo test --workspace --all-features` and the wasm check. Expected: PASS.
- [x] **Step 5:** Commit `feat(proto): sans-IO TAK protocol negotiation and ping`.

---

### Task 9: Fuzz targets and M0 sign-off

*Evidence (2026-12-12):* `cargo fuzz` smoke runs on `x86_64-unknown-linux-gnu`: `cot_xml` 2,457,342 runs, `mesh` 3,451,188, `stream_v0` 75,041, `stream_v1` 1,481,439; 60 s each, no crash after the name-validation fix. The crash input that parsed `<contactpoint=...>` is committed as a corpus regression and a unit test. `just ci` runs 50 tests, Wasm and contracts; Bessemer Level 1 gates CI. Live ATAK/TAK Server characterization remains blocked (#3), so fixtures are synthetic.

**Files:**
- Create: `fuzz/Cargo.toml`, `fuzz/fuzz_targets/{cot_xml.rs,mesh.rs,stream_v1.rs,stream_v0.rs}`, `testdata/README.md`

- [x] **Step 1:** Write four cargo-fuzz targets. Each feeds arbitrary bytes to `Event::from_xml`, `mesh_decode` or `StreamDecoder::push`+`next` (both versions). Check for panics and unbounded buffering. Exercise arbitrary chunk boundaries and include the regression corpus.
- [x] **Step 2:** Run each target with `cargo +nightly fuzz run <target> -- -max_total_time=60`. Expected: no crashes. Convert every crash into a regression test in the owning crate, then fix it.
- [x] **Step 3:** In `testdata/README.md`, write down where each fixture came from, and link to the capture steps on the wiki page [Interop-Testing](Interop-Testing).
- [x] **Step 4:** Remove the scaffold’s nextest empty-suite allowance. Run `just ci` and record the results along with the bounded fuzz smoke runs, fixture provenance, named product versions and any remaining capture gaps. Link the characterization cases and live results supporting each compatibility claim.
- [x] **Step 5:** Run Bessemer at Level 1, resolve applicable findings and set its gate to fail on errors. Commit the fuzz targets and update the roadmap with M0 evidence.
