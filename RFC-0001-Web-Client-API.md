# RFC-0001: Web Client API

*Status:* **Accepted** (revised 2026-12-11) · *Decision:* [ADR-0012](ADR-0012-TAK-Compatible-Web-Auth-and-Stream) · *Supersedes the design in:* [ADR-0005](ADR-0005-Browser-Session-Transport)
*Normative specs:* [`otak-api.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/openapi/otak-api.yaml), [`tak-streams.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/asyncapi/tak-streams.yaml). See [Web-Services](Web-Services).

## Summary
This RFC defines how browser clients (otak-wasm, and the official WebTAK) log in to otak-server, exchange live CoT and onboard devices.

## Revision note
The first draft defined otakrs-only endpoints: `POST /otak/api/v1/session` with an `otak_session` cookie and a CSRF header, and a stream at `/otak/api/v1/stream`. Analysis of TAK Server 5.9 and WebTAK 4.10 ([Research-TAK-gov-Artifacts](Research-TAK-gov-Artifacts)) showed that TAK already has a browser path. The design was revised to reuse it, so that one web client works against both servers.

## Motivation
Browsers cannot use the TAK TLS stream on 8089 or present a client certificate made at run time. The web client needs a supported path that still respects the server's groups and auth.

## Design
### Authentication (TAK-compatible)
| Method & path | Behaviour |
|---|---|
| `POST /oauth/token` | Form body `grant_type=password&username=&password=` (or `grant_type=refresh_token`). Returns `{access_token, token_type, expires_in, refresh_token}` and sets `access_token=<jwt>; HttpOnly; Secure; SameSite=Strict`. |
| Any request | Token accepted as `Authorization: Bearer <jwt>` or as the `access_token` cookie. The token lifetime equals the session timeout (default 12 h). |

Use the strict cookie policy and verify WebSocket origins for cookie-authenticated upgrades. The M6 threat model must cover cross-site requests to state-changing routes and specify their CSRF controls.

### Live stream (TAK-compatible)
- `wss://host:8443/takproto/1`, authenticated by the cookie or a Bearer token.
- Each binary WebSocket message is **one v1 stream frame**: `0xBF`, a varint length, then the `TakMessage`. Text messages are not used. See [Standard-Framing](Standard-Framing).
- The server delivers group-filtered CoT. A message the client sends is processed as if the session user's EUD had sent it on 8089. For SA types, the event `uid` must be the session's web UID (`WEB-<id>`).
- Keepalive uses WebSocket ping/pong. CoT pings are not needed on this channel.

### otakrs extensions (`/otak/api/v1`, otak-server only)
| Method & path | Purpose |
|---|---|
| `GET /capabilities` | Feature discovery. A `404` means a TAK Server, so the client uses only the TAK-compatible features. |
| `GET` / `DELETE /session` | Who the caller is, and logout (revokes the token and clears the cookie). |
| `POST /enrollment-tokens`, `DELETE /enrollment-tokens/{id}` | One-time ATAK enrollment tokens, `tak://com.atakmap.app/enroll?…` |
| `GET /enrollment-tokens/{id}/qr.svg` | QR code of the token URI |
| `GET /connection-package?platform=&mode=` | Connection data package zip ([Standard-Data-Packages](Standard-Data-Packages)) |
| `POST /certs` | Sign a CSR generated in the browser and return PEM |

### JS surface (`otak-wasm`)
```ts
const c = await Otak.connect({ baseUrl });     // probes /otak/api/v1/capabilities
await c.login(user, pass);                     // POST /oauth/token
c.onEvent((ev: CotEventJson) => …);            // frames from /takproto/1
await c.send(ev);
if (c.capabilities.includes("connection-package")) {
  const pkg: Blob = await c.connectionPackage("atak");
}
```

## Alternatives
- **mTLS in the browser with an imported certificate.** Users would have to import a certificate by hand. Too poor a user experience.
- **Our own session and stream endpoints (the first draft).** They work only with otak-server, so they were rejected.
- **Server-sent events plus POST.** Two channels, and binary support is weak.

## Security considerations
- RFC 9700 §2.4 prohibits the resource owner password credentials grant under current OAuth security guidance. The TAK-compatible password grant is a legacy interoperability exception. The M6 implementation plan must define how deployments opt in and how the mode is tested. Track OIDC Authorization Code with PKCE for production browser login in M8. [RFC 9700 §2.4](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.4)
- Enrollment tokens are single use, expire after 15 min by default, and are stored as hashes.
- The stream applies the same group ACL as port 8089.

## Interop impact
The design follows TAK Server 5.9. The official WebTAK may also work against otak-server, and M6 will test that.

## Unresolved questions
- Should the JSON event form exposed by otak-wasm be a stable, versioned public schema?
