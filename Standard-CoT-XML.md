# Standard: CoT XML (TAK Protocol v0)

## Event
```xml
<event version="2.0" uid="ANDROID-35482910482910" type="a-f-G-U-C"
       time="2026-12-11T17:00:00.000Z" start="2026-12-11T17:00:00.000Z"
       stale="2026-12-11T17:05:00.000Z" how="m-g">
  <point lat="32.840695" lon="-83.632402" hae="105.4" ce="9.8" le="15.2"/>
  <detail>
    <contact callsign="ALPHA-1" endpoint="*:-1:stcp"/>
    <__group name="Cyan" role="Team Lead"/>
    <status battery="88"/>
    <takv device="Pixel 8" platform="ATAK-CIV" os="14" version="5.5.1.8"/>
  </detail>
</event>
```

## Attributes
| Attribute | Required | Rule |
|---|---|---|
| `version` | yes | `"2.0"` |
| `uid` | yes | Stable per entity. ATAK uses `ANDROID-<id>`. |
| `type` | yes | MIL-STD-2525 hierarchy: `a`(atom)-affiliation-dimension-function… |
| `how` | yes | e.g. `m-g` (machine GPS), `h-e` (human entered), `h-g-i-g-o` (ping) |
| `time`, `start`, `stale` | yes | RFC 3339 UTC |
| `access` | no (but see rule) | MIL-STD-6090 makes it required. New events should set it. A missing or empty value means `"Undefined"`. |
| `qos`, `opex` | no | Pass through unchanged |
| `caveat`, `releaseableTo` | no | Pass through unchanged. They map to TAK Protocol v1 fields 16 and 17. |

**Affiliation** (2nd field): `p` pending, `u` unknown, `a` assumed friend, `f` friend, `n` neutral, `s` suspect, `h` hostile, `j` joker, `k` faker, `o` none, `x` other.
**Dimension** (3rd field): `P` space, `A` air, `G` ground, `S` surface, `U` subsurface, `X` other, `F` SOF.

## Timestamps
- Writers must emit UTC with exactly 3 fractional digits and `Z`. Example: `2026-12-11T17:00:00.123Z`.
- Readers must accept a missing fraction, 1–9 fractional digits, and a `+00:00` offset.
- Drop digits after the third without rounding. `1969-12-31T23:59:59.999999999Z` is −1 Unix millisecond. Accept four-digit years in XML. Reject pre-epoch values when encoding unsigned v1 times and reject v1 values beyond `9999-12-31T23:59:59.999Z` when decoding. Never wrap or clamp.

## Point
- WGS84 `lat` and `lon`. `hae` in metres. `ce` and `le` in metres.
- **Unknown sentinel:** `9999999.0`. Readers must fill in the sentinel when `hae`, `ce` or `le` is missing. Writers emit it as `9999999`.
- Upstream protobuf comments use `999999` (6 nines) for unknown. Readers must treat **any value ≥ 999999** as unknown, and must relay the value unchanged.

## Detail
- `<detail>` is open-ended. Plugins add arbitrary elements.
- Implementations must preserve unknown direct children of `<detail>` and their order. The inner XML of each child must stay byte-identical, including CDATA and comments. ([ADR-0001](ADR-0001-Lossless-Detail-Model))
- Well-known children: `contact`, `__group`, `status`, `takv`, `track`, `precisionlocation`, `uid` (Droid), `remarks`, `link`, `__chat`, `usericon`, `color`, `strokeColor`, `archive`.
- The maximum serialized event size is **8 MiB**. Inputs above that are rejected.

## Well-known event types
| Type | Meaning |
|---|---|
| `a-f-G-U-C` | Friendly ground unit (EUD self-SA) |
| `b-t-f` | GeoChat message |
| `b-m-p-s-p-i` | Spot map point |
| `b-f-t-r` | File transfer request |
| `t-x-c-t` / `t-x-c-t-r` | Ping / pong |
| `t-x-takp-v` / `-q` / `-r` | Protocol negotiation |
| `t-x-d-d` | Delete (remove a uid from the map) |
