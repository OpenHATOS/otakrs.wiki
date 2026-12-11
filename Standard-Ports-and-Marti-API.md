# Standard: Ports & Marti API

## Ports
| Port | Protocol | Purpose | Auth | otakrs server |
|---|---|---|---|---|
| 8087 | TCP | Plain CoT stream | none | Off by default. `--insecure-tcp` turns it on. |
| 8088 | TCP | `stcp` streaming CoT (upstream option, commented out by default) | none | not planned |
| 8089 | TLS | CoT stream | mTLS | M3 |
| 8090 | TLS | CoT stream with LDAP username/password (upstream option) | TLS + LDAP | M8 |
| 8443 | HTTPS | Marti REST, web UI | mTLS, or a session (web) | M3 / M6 |
| 8444 | HTTPS | Federation HTTPS connector (federation truststore) | mTLS (federate) | M8 |
| 8446 | HTTPS | Enrollment + Marti | HTTP Basic | M3 |
| 9000 | TLS | Federation v1 (CoT stream) | mTLS (federate) | M8 |
| 9001 | gRPC/TLS | Federation v2 | mTLS (federate) | M8 |

## Marti endpoints (MVP set)
| Method & path | Purpose | Milestone |
|---|---|---|
| `GET /Marti/api/version` | Plain-text version string | M3 |
| `GET /Marti/api/version/config` | JSON server config | M3 |
| `GET /Marti/api/tls/config` | Certificate config ([Enrollment](Standard-Certificate-Enrollment)) | M2 client / M3 server |
| `POST /Marti/api/tls/signClient/v2` | Sign a CSR | M2 / M3 |
| `GET /Marti/api/clientEndPoints` | Connected and recent clients | M3 |
| `POST /Marti/sync/missionupload?hash=&filename=&creatorUid=` | Upload a data package (multipart `assetfile`; PUT is rejected) | M3 |
| `GET /Marti/sync/missionquery?hash=` | Check whether a package exists | M3 |
| `GET /Marti/sync/content?hash=` | Download a package | M3 |
| `/Marti/api/missions/*` | Mission API (data sync) | M8 |
| `POST /oauth/token` (root, not `/Marti`) | Web login, password grant | M6 |
| `wss /takproto/1` (root) | Browser CoT stream, v1 frames | M6 |

Full upstream list: [Reference-TAK-Server-5.9-Endpoints](Reference-TAK-Server-5.9-Endpoints). Our spec: [Web-Services](Web-Services).

Most JSON APIs use TAK Server's `ApiResponse` wrapper: `{"version":"3","type":"…","data":…,"messages":[],"nodeId":"…"}`. Some endpoints, such as `contacts/all`, return bare arrays. The spec marks each one. Capture real responses into `testdata/marti/` before implementing each endpoint.
