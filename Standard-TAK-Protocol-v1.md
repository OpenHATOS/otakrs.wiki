# Standard: TAK Protocol v1 (protobuf)

Package `atakmap.commoncommo.protobuf.v1`, proto3. otakrs writes its own `.proto` files from this table. See [ADR-0002](ADR-0002-Own-Proto-Definitions).

```proto
message TakMessage   { TakControl takControl = 1; CotEvent cotEvent = 2; }
message TakControl   { uint32 minProtoVersion = 1; uint32 maxProtoVersion = 2; string contactUid = 3; }
message CotEvent {
  string type = 1; string access = 2; string qos = 3; string opex = 4; string uid = 5;
  uint64 sendTime = 6; uint64 startTime = 7; uint64 staleTime = 8;   // ms since Unix epoch
  string how = 9; double lat = 10; double lon = 11; double hae = 12;
  double ce = 13; double le = 14; Detail detail = 15;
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
- `sendTime` is the XML `time`. `startTime` is `start`. `staleTime` is `stale`.
- **Typed promotion.** The *first* detail child named `contact`, `__group`, `precisionlocation`, `status`, `takv` or `track` goes into its typed field only when all of these hold:
  1. it has no child content,
  2. every attribute it carries exists in that message's schema,
  3. every numeric attribute (`battery` as u32; `speed` and `course` as f64) parses and formats back to the identical string.
- Everything else, including later duplicates of a typed element, goes into `xmlDetail` in its original order. `xmlDetail` holds the children of `<detail>` without the wrapper.
- An empty string in a typed message means that the attribute is absent.
- **Proto → XML:** typed elements are written first (in field order), then the `xmlDetail` content. Round-trips preserve content but not the interleaving of typed and xml elements.
