# Research: TAK Ecosystem

*Date: 2026-12-11. Status: living document.*

## 1. Origin
TAK began in 2010 at AFRL Rome (NY) as the *Tactical Assault Kit*. It was built on the NASA WorldWind Android engine to give SOF Blue Force Tracking on COTS phones. The [TAK Product Center (TPC)](https://github.com/TAK-Product-Center) now maintains the suite. The civilian baselines are open source: ATAK-CIV, TAK Server, TAKX and TAK VR. ATAK-MIL (Type-1 crypto, military waveforms) stays restricted and is out of scope.

## 2. Topology
- **EUDs (end-user devices):** ATAK (Android), iTAK (iOS), WinTAK/TAKX (Windows), and web clients (WebTAK, CloudTAK). They render maps, elevation and MIL-STD-2525 symbols.
- **Mesh:** EUDs send CoT to each other over UDP multicast on MANET radios (TrellisWare, Silvus, Persistent, Meshtastic) without a server.
- **Server:** when backhaul exists, EUDs keep a persistent TLS stream to a TAK Server. The server routes and filters CoT by group, syncs missions, hosts data packages and federates with other servers.

## 3. Who otakrs must interoperate with
| Peer | Role relative to otakrs | Must-have behaviour |
|---|---|---|
| Official TAK Server (Java) | Our clients connect to it | mTLS stream on 8089, negotiation to v1, ping, enrollment on 8446, Marti REST on 8443 |
| ATAK-CIV | Connects to our server | Enrollment on 8446, `tls/config`, `t-x-takp-v`, v1 upgrade, CoT relay, data packages |
| iTAK / WinTAK / TAKX | Secondary clients of our server | Same server surface |
| Mesh peers | Peers of our clients | `239.2.3.1:6969` (SA), `224.10.10.1:17012` (GeoChat), mesh header |

The normative details are on the [Standards](Standards) pages.

## 4. Corrections to the source report
1. GoATAK supports protocol **v0 (XML) and v1 (protobuf)**, not "XML (v1) and Protobuf (v2)". TAK Protocol has no v2.
2. Federation v2 on port 9001 is **gRPC**, not a CoT stream.
3. Stream negotiation is a three-message CoT handshake (`t-x-takp-v`, `-q`, `-r`), not a generic `<protocol>` exchange. See [Standard-Stream-Negotiation](Standard-Stream-Negotiation).
4. `takproto` is both a Python package (snstac) and an unrelated Rust crate.

## 5. Open-source landscape
| Project | Language | Kind | Notes |
|---|---|---|---|
| [TAK-Product-Center/Server](https://github.com/TAK-Product-Center/Server) | Java | Server | Spring Boot, PostgreSQL/PostGIS, Ignite. Primary conformance target. |
| [atak-civ](https://github.com/TAK-Product-Center/atak-civ) | Java/C++ | Android client | `commoncommo` holds `protocol.txt` |
| [OpenTAKServer](https://github.com/brian7704/OpenTAKServer) | Python | Server | Enrollment, missions, RabbitMQ, MediaMTX |
| [FreeTAKServer](https://github.com/FreeTAKTeam/FreeTakServer) | Python | Server | Federation, ExCheck |
| [taky](https://github.com/tkuester/taky) | Python | Router + DPS | About 2k SLOC, runs on a Pi |
| [GoATAK](https://github.com/kdudkov/goatak) | Go | Server + web client | Easy to run in CI |
| [CloudTAK](https://github.com/dfpc-coe/CloudTAK) | TS/Vue | Web client + ETL | Reference for the web UX |
| [PyTAK](https://github.com/snstac/pytak) / [takproto](https://github.com/snstac/takproto) | Python | Libraries | Source of golden vectors |
| [node-CoT](https://github.com/dfpc-coe/node-CoT) | TS | Library | GeoJSON ↔ CoT |

## 6. Rust prior art
| Crate | Scope | Assessment |
|---|---|---|
| [`takproto`](https://docs.rs/crate/takproto/latest) 0.4.x | protobuf + XML + mTLS client | Client-oriented. Mixes transport policy into the codec. |
| [`cot-proto`](https://docs.rs/crate/cot-proto/latest) 0.5.x | CoT XML serde | Loses unknown `<detail>` content |
| [`rustak`](https://docs.rs/crate/rustak/latest) 0.1.x | Tokio CoT over TCP/UDP | XML only |
| `cottak`, `cot_publisher` | Publishers | Useful because they bundle `protocol.txt` |

Conclusion: otakrs owns its wire crates. See [ADR-0001](ADR-0001-Lossless-Detail-Model) and [ADR-0002](ADR-0002-Own-Proto-Definitions).

## Sources
- TAK Product Center GitHub organization (official ATAK-CIV, TAK Server, TAKX, VR): https://github.com/TAK-Product-Center
- TAK Protocol description: https://takproto.readthedocs.io/en/latest/tak_protocols/
- protocol.txt: https://github.com/deptofdefense/AndroidTacticalAssaultKit-CIV/blob/master/commoncommo/core/impl/protobuf/protocol.txt
- cottak protocol.txt copy: https://docs.rs/crate/cottak/0.1.1/source/src/proto/protocol.txt
- takproto negotiation code: https://docs.rs/crate/takproto/latest/source/src/xml.rs
- node-tak: https://app.unpkg.com/@tak-ps/node-tak@12.20.0/files/index.ts
- FastTAK enrollment: https://pounde.github.io/FastTAK/certificates
- Meshtastic TAK notes: https://meshtastic.org/docs/software/apple/developer/tak-protocol/
- TAK Alliance: https://www.takalliance.org/
