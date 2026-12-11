# ADR-0005: The browser client uses a session plus a WebSocket, not mTLS

*Status:* **Superseded** by [ADR-0012](ADR-0012-TAK-Compatible-Web-Auth-and-Stream) · *Date:* 2026-12-11

## Context
Browsers cannot open raw TCP, and they cannot present a client certificate generated at run time.

## Decision
The WASM client logs in to otak-server (password, later OIDC), gets an HttpOnly session cookie and opens `wss://host:8443/otak/api/v1/stream`. Each binary frame holds one `TakMessage`. Enrollment endpoints stay available so the page can produce certs and ATAK connection packages. Details: [RFC-0001](RFC-0001-Web-Client-API).

## Consequences
+ Works in every browser.
- The WASM client works only with otak-server, not with the official TAK Server (which uses its own WebTAK auth). This is accepted.
