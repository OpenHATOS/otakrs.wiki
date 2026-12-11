# ADR-0012: Web clients use TAK-compatible OAuth and `/takproto/1`

*Status:* Accepted · *Date:* 2026-12-11 · *Supersedes:* [ADR-0005](ADR-0005-Browser-Session-Transport)

## Context
ADR-0005 designed an otakrs-only browser path: a cookie session and `wss://…/otak/api/v1/stream`. Analysis of TAK Server 5.9 and WebTAK 4.10 ([Research-TAK-gov-Artifacts](Research-TAK-gov-Artifacts)) shows that the official stack already has a browser path:
- an OAuth2 password grant at `POST /oauth/token`, which returns a JWT and sets an `access_token` cookie;
- a binary WebSocket at `/takproto/1`, where each message is one v1 stream frame.

## Decision
otak-server implements the same two interfaces, with the same paths, framing, cookie name and token sources (Bearer header, cookie). `otak-wasm` uses them, so it works against **both** otak-server and the official TAK Server. The extra otakrs onboarding features (enrollment tokens, QR codes, connection packages, browser CSR) live under `/otak/api/v1`. `otak-wasm` turns them on only after it finds `GET /otak/api/v1/capabilities`.

Specs: [`otak-api.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/openapi/otak-api.yaml), [`tak-streams.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/asyncapi/tak-streams.yaml).

## Consequences
+ One web client works with both servers. The official WebTAK may also work against otak-server, and that will be tested in M6.
+ No custom stream protocol to maintain.
- We must match the token endpoint's error and cookie behaviour exactly. Contract tests are needed.
- The password grant is a legacy TAK interoperability exception to current OAuth guidance. Define enablement and compatibility testing in the M6 plan. Track OIDC Authorization Code with PKCE for production browser login in M8. [RFC 9700 §2.4](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.4)
