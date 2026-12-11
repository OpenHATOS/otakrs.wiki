# RFC-0001: Web Client API

*Status:* Draft · *Date:* 2026-12-11 · Related: [ADR-0005](ADR-0005-Browser-Session-Transport)

## Summary
This RFC defines the HTTP and WebSocket API that `otak-wasm` (and any web page) uses to log in to otak-server, manage certificates and exchange live CoT. All endpoints live under `/otak/api/v1` on port 8443.

## Motivation
Browsers cannot use the TAK TLS stream on 8089 or present a client certificate made at run time. The WASM client needs a supported path that still respects the server's groups and auth.

## Design
### Auth
| Method & path | Body / result |
|---|---|
| `POST /otak/api/v1/session` | `{username, password}` gives `204` + `Set-Cookie: otak_session=…; HttpOnly; Secure; SameSite=Strict` |
| `GET /otak/api/v1/session` | `{username, uid, groups[], expires}` or `401` |
| `DELETE /otak/api/v1/session` | logout |
| `GET /otak/api/v1/oidc/login` | (M8) redirects to the IdP |

Every state-changing request needs the `X-Otak-CSRF` header, whose value comes from `GET /session`.

### Certificates and packages
| Method & path | Purpose |
|---|---|
| `POST /otak/api/v1/enrollment-tokens` | Creates a one-time token. Returns `{token, uri: "tak://com.atakmap.app/enroll?…", expires}` |
| `GET /otak/api/v1/enrollment-tokens/{t}/qr.svg` | QR code for ATAK |
| `GET /otak/api/v1/connection-package?platform=atak\|itak\|wintak` | A data package zip ([Standard-Data-Packages](Standard-Data-Packages)) |
| `POST /otak/api/v1/certs` | Signs a CSR that the browser generated (`otak-pki` in wasm). Returns PEM + chain. |

### Live stream
- `GET wss://host:8443/otak/api/v1/stream` (cookie auth). Subprotocol: `tak.v1`.
- Each binary message is one **TakMessage** with no `0xBF` header. Text messages are not allowed.
- The server sends the client's group-filtered CoT. A message the client sends is processed as if the session user's EUD had sent it on 8089. The client must set `uid` to its own UID (`WEB-<session-uid>`); events with any other UID are rejected for SA types.
- Keepalive uses WS ping/pong every 20 s. CoT pings are not used.

### JS surface (`otak-wasm`)
```ts
const c = await Otak.connect({ baseUrl });
await c.login(user, pass);
c.onEvent((ev: CotEventJson) => …);     // ev is the JSON form of otak_cot::Event
await c.send(ev);
const pkg: Blob = await c.connectionPackage("atak");
```

## Alternatives
- **mTLS in the browser with an imported certificate.** Users would have to import a certificate by hand. Too poor a user experience.
- **Server-sent events plus POST.** Two channels, and binary support is weak.

## Security considerations
- Session lifetime is 12 h. Cookies are always HttpOnly and Secure.
- Enrollment tokens are single use and expire after 15 min.
- The stream applies the same group ACL as 8089.

## Interop impact
None on TAK wire standards. This API is specific to otakrs.

## Unresolved questions
- Should the JSON event form be a stable public schema (versioned), or internal to `otak-wasm`?
- Should an otak-server act as a proxy so that the WASM client can reach an official TAK Server?
