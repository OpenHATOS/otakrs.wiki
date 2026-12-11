# Web Services

The otak-server design specifies three kinds of interface. Each one has a machine-readable spec in the repo under [`api/`](https://github.com/OpenHATOS/otakrs/tree/main/api). Those spec files are the source of truth. This page explains them.

| Spec | Format | Covers | Compatible with |
|---|---|---|---|
| [`api/openapi/marti-api.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/openapi/marti-api.yaml) | OpenAPI 3.1 | The subset of the TAK Server Marti REST API that we implement: version, enrollment, profiles, contacts, groups, data packages | ATAK, iTAK, WinTAK, WebTAK, TAK Server clients |
| [`api/openapi/otak-api.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/openapi/otak-api.yaml) | OpenAPI 3.1 | `/oauth/token` (TAK-compatible) + otakrs extensions under `/otak/api/v1`: capabilities, session, enrollment tokens and QR, connection packages, browser CSR | WebTAK login flow; otak-wasm |
| [`api/asyncapi/tak-streams.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/asyncapi/tak-streams.yaml) | AsyncAPI 3.1 | The `/takproto/1` WebSocket, the 8089/8087 CoT stream with negotiation and ping, mesh multicast | Everything TAK |

## How the specs are made and kept honest
- **Traceability.** Every Marti operation has an `x-tak-source` (`class#method` in TAK Server 5.9) and an `x-otak-milestone`. A shape that has not yet been confirmed against a captured response carries `x-otak-verified: false`.
- **Sources.** The specs come from the TAK Server 5.9 classes: request mappings, `@RequestParam` names and defaults, and DTO fields. See [Research-TAK-gov-Artifacts](Research-TAK-gov-Artifacts). The full list of 443 upstream endpoints is on [Reference-TAK-Server-5.9-Endpoints](Reference-TAK-Server-5.9-Endpoints).
- **Rules.**
  - A PR that changes a handler in `otak-server` must update the matching spec.
  - The three specs passed standalone validation on 2026-12-11 with Redocly 2.91.0 and AsyncAPI CLI 6.3.1. The M0 workflow runs the locked validators via `just api`.
  - Starting with M2 client work and M3 server work, add contract tests against the applicable examples and sanitized upstream captures. M6 adds browser authentication and WebSocket contract tests.
  - Check `otak-marti` client types against the same schemas as those types are implemented.
- **Rendering.** Open the files in any OpenAPI viewer. CI will publish rendered docs to GitHub Pages (M7).

## Authentication summary
| Port | Who | Mechanism |
|---|---|---|
| 8089 | EUD CoT stream | Mutual TLS |
| 8443 | EUD and admin REST | Mutual TLS, or a Bearer JWT / `access_token` cookie |
| 8443 `/takproto/1` | Browser CoT | `access_token` cookie or Bearer JWT, from `POST /oauth/token` |
| 8446 | Enrollment | HTTP Basic (username + password, or username + one-time enrollment token) |

## Endpoints by milestone
| Milestone | Endpoints |
|---|---|
| M2 (client) | `GET /Marti/api/tls/config`, `POST /Marti/api/tls/signClient/v2` |
| M3 (server MVP) | Version (3), enrollment (3), profiles (2), `clientEndPoints`, `contacts/all`, `groups/all`, `sync/missionupload`, `missionquery`, `content` |
| M6 (web) | `POST /oauth/token`, `/otak/api/v1/*`, `wss /takproto/1` |
| M8 | `groups/active`, `sync/upload`, `sync/search`, Mission API (`/Marti/api/missions/*`, 113 upstream endpoints) |
