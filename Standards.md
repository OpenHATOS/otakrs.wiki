# Standards

These pages are **normative**. They describe what otakrs must emit and accept to interoperate with ATAK, TAK Server and other TAK products. A code change that breaks one of these pages is a bug. A change to these pages needs an [RFC](RFC-Process) or a cited capture from a real TAK product.

| Page | Covers | Implemented in | Verified against capture |
|---|---|---|---|
| [CoT XML](Standard-CoT-XML) | Event schema, timestamps, sentinels, the detail model | `otak-cot` | **partly**: event attributes match the official `cotevent.proto` |
| [TAK Protocol v1](Standard-TAK-Protocol-v1) | Protobuf messages, typed detail promotion | `otak-proto` | **yes**: official TAK Server 5.9 `.proto` files |
| [Framing](Standard-Framing) | Mesh header, v0 and v1 stream framing, size limits | `otak-proto::frame` | **partly**: v1 and WebSocket framing confirmed by WebTAK 4.10 |
| [Stream Negotiation & Keepalive](Standard-Stream-Negotiation) | `t-x-takp-*`, `t-x-c-t` | `otak-proto::negotiate` | not yet |
| [Ports & Marti API](Standard-Ports-and-Marti-API) | Port map, REST endpoints | `otak-marti`, `otak-server` | **partly**: TAK Server 5.9 classes |
| [Certificate Enrollment](Standard-Certificate-Enrollment) | `tls/config`, `signClient/v2` | `otak-pki`, `otak-server` | **partly**: TAK Server 5.9 classes |
| [Data Packages](Standard-Data-Packages) | Zip layout, manifest, `.pref`, QR URI | `otak-datapkg` | **partly**: iTAK `.pref` and upload servlet |

External references: [TAK Product Center](https://github.com/TAK-Product-Center) (official ATAK-CIV and TAK Server source), MITRE CoT (2005), MIL-STD-2525, ATAK-CIV `protocol.txt`, RFC 3339, RFC 2986 (PKCS#10), RFC 7292 (PKCS#12).

**Verification status.** These pages draw on `protocol.txt`, community implementations (takproto, node-tak, PyTAK, OpenTAKServer) and secondary documentation. Some details have not yet been checked against a capture from a real product: the `.pref` keys, the JSON shape of the Marti responses, the `signClient/v2` response format and the `fileshare` detail. Mark a page *verified* only when a golden vector in `testdata/` confirms it.
