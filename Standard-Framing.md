# Standard: Framing

## Mesh (UDP multicast)
| Channel | Group:Port |
|---|---|
| SA | `239.2.3.1:6969` |
| GeoChat | `224.10.10.1:17012` |

Datagram: `0xBF <version> 0xBF <payload>`. Version `0x00` means a CoT XML payload. `0x01` means a `TakMessage`.
Receivers must also accept **bare XML** datagrams (a first non-whitespace byte of `<`, after an optional UTF-8 BOM).

## Stream v0 (TCP/TLS, XML)
- Concatenated `<event>…</event>` documents with **no delimiter**. Writers should add `\n` after each event.
- Readers split on the `</event>` close tag and must ignore it inside `<![CDATA[…]]>` and `<!--…-->`. Before `<event`, readers skip any BOM, whitespace and `<?xml …?>`.
- An event that does not finish within 8 MiB is a fatal error, and the buffer is discarded.

## Stream v1 (TCP/TLS, protobuf)
- Repeated `0xBF <varint length> <TakMessage bytes>`. The length is an unsigned base-128 varint of at most 10 bytes.
- A length over **8 MiB** (`MAX_FRAME_LEN`) must be rejected **before** any allocation.
- A first byte other than `0xBF` is a fatal `BadMagic` error.
- An incomplete varint or payload means "wait for more bytes".

## WebSocket (`/takproto/1`)
- Each **binary** WebSocket message carries exactly **one v1 stream frame** (`0xBF` + varint length + TakMessage). This is a protobuf delimited message with a `0xBF` prefix.
- There is no negotiation: the channel is v1 from the start.
- Receivers must reject a message shorter than 2 bytes or one whose first byte is not `0xBF`, which is what WebTAK 4.10 does.
- Source evidence: WebTAK 4.10 client code and TAK Server 5.9 `TakProtoWebSocketHandler`. Runtime compatibility is tracked in [Interop Testing](Interop-Testing).

## Version switch
After negotiation (see [Standard-Stream-Negotiation](Standard-Stream-Negotiation)), the decoder changes version **in place**. Any bytes already buffered after the switch point are decoded as v1.
