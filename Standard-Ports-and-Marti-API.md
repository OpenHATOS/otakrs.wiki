# Standard: Ports & Marti API

## Ports
| Port | Protocol | Purpose | Auth | otakrs server |
|---|---|---|---|---|
| 8087 | TCP | Plain CoT stream | none | Off by default. `--insecure-tcp` turns it on. |
| 8089 | TLS | CoT stream | mTLS | M3 |
| 8443 | HTTPS | Marti REST, web UI | mTLS, or a session (web) | M3 / M6 |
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
| `PUT /Marti/sync/missionupload?hash=&filename=&creatorUid=` | Upload a data package | M3 |
| `GET /Marti/sync/missionquery?hash=` | Check whether a package exists | M3 |
| `GET /Marti/sync/content?hash=` | Download a package | M3 |
| `/Marti/api/missions/*` | Mission API (data sync) | M8 |

Responses follow TAK Server's shape: `{"version":"3","type":"…","data":…}` wrappers for JSON APIs. Capture real responses into `testdata/marti/` before implementing each endpoint.
