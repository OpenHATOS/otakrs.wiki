# Standard: TAK Protocol v1 (protobuf)

Package `atakmap.commoncommo.protobuf.v1`, proto3. otakrs writes its own `.proto` files from this table. See [ADR-0002](ADR-0002-Own-Proto-Definitions).

**Verified** on 2026-12-11 against the official TAK Server 5.9-RELEASE-24 `takserver-protobuf` schema. See [Research-TAK-gov-Artifacts](Research-TAK-gov-Artifacts).

```proto
message TakMessage   { TakControl takControl = 1; CotEvent cotEvent = 2;
                       uint64 submissionTime = 3; uint64 creationTime = 4; }  // 3,4: server-side ms timestamps; clients may omit
message TakControl   { uint32 minProtoVersion = 1; uint32 maxProtoVersion = 2; }  // 0 means 1
message CotEvent {
  string type = 1; string access = 2; string qos = 3; string opex = 4;
  string caveat = 16; string releaseableTo = 17;                     // optional
  string uid = 5;
  uint64 sendTime = 6; uint64 startTime = 7; uint64 staleTime = 8;   // ms since Unix epoch
  string how = 9; double lat = 10; double lon = 11; double hae = 12;
  double ce = 13; double le = 14; Detail detail = 15;               // hae/ce/le unknown: see below
}
message Detail {
  string xmlDetail = 1; Contact contact = 2; Group group = 3;
  PrecisionLocation precisionLocation = 4; Status status = 5; Takv takv = 6; Track track = 7;
}
message Contact           { string endpoint = 1; string callsign = 2; }
message Group             { string name = 1; string role = 2; }
message PrecisionLocation { string geopointsrc = 1; string altsrc = 2; }
message Status            { uint32 battery = 1; }
message Takv              { string device = 1; string platform = 2; string os = 3; string version = 4; }
message Track             { double speed = 1; double course = 2; }
```

## XML ↔ protobuf mapping
- **`access`:** MIL-STD-6090 now requires it. A missing or empty value means CoT `"Undefined"`, and XML `access="Undefined"` is sent as an omitted field.
- **Unknown position values:** the protobuf comments say `999999`, and CoT XML uses `9999999`. Readers must treat both as unknown. Writers emit the value they received unchanged. New values use `9999999`, which is what ATAK emits.
- `caveat` and `releaseableTo` map to the `<event>` attributes of the same names.
- `TakMessage.takControl` is optional. If it is missing, the previously reported control values stay in effect.
- `sendTime` is the XML `time`. `startTime` is `start`. `staleTime` is `stale`.
- **Typed promotion.** A detail child named `contact`, `__group`, `precisionlocation`, `status`, `takv` or `track` goes into its typed field only when its name occurs exactly once and all of these hold ([RFC-0002](RFC-0002-Lossless-Detail-Promotion)). Count even ineligible occurrences.
  1. it has no child content,
  2. every attribute it carries exists in that message's schema and survives reconstruction, including presence (no explicit empty strings or missing numeric attributes),
  3. every numeric attribute (`battery` as u32; `speed` and `course` as f64) parses and formats back to the identical string.
- Everything else, including every occurrence of a repeated name, goes into `xmlDetail` in its original order. `xmlDetail` holds the children of `<detail>` without the wrapper.
- An empty string in a typed message means that the attribute is absent.
- **Receivers:** if a sender breaks the rules and the same element appears both typed and in `xmlDetail`, keep the `xmlDetail` copy and ignore the typed one. Upstream `detail.proto` requires this. [RFC-0002](RFC-0002-Lossless-Detail-Promotion) resolves sender policy; product verification is separate.
- `xmlDetail` must not carry an XML declaration or the `<detail>` wrapper. Receivers wrap it and parse it as UTF-8.
- **Proto → XML:** typed elements are written first (in field order), then the `xmlDetail` content. Round-trips preserve content but not the interleaving of typed and xml elements.
