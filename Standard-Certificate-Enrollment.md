# Standard: Certificate Enrollment

Enrollment is how ATAK, iTAK and otakrs clients get a client certificate using a username and password.

## Flow
1. The client calls `GET https://<host>:8446/Marti/api/tls/config` with HTTP Basic auth. The response is XML:
   ```xml
   <?xml version="1.0" encoding="UTF-8" standalone="yes"?><ns2:certificateConfig xmlns="http://bbn.com/marti/xml/config" xmlns:ns2="com.bbn.marti.config"><nameEntries><nameEntry name="O" value="TAK"/><nameEntry name="OU" value="TAK"/></nameEntries></ns2:certificateConfig>
   ```
   The response has no `validityDays` attribute; validity comes from the server's `<TAKServerCAConfig validityDays="…">`. The `Content-Type` follows `Accept` even when the body is XML: `Accept: application/json` returns the same XML body with `Content-Type: application/json`.
2. The client generates a key pair (RSA-2048 for broad compatibility; P-256 may be offered) and a PKCS#10 CSR. The CSR subject is `CN=<username>` plus **every** returned `nameEntry`. A CSR with only `CN` is rejected (`500`, `CSR validation failed` in the server log).
3. `POST https://<host>:8446/Marti/api/tls/signClient/v2?clientUid=<uid>&version=<app-version>`. The body is a PKCS#10 CSR in base64 DER, with or without PEM armour, sent as `Content-Type: text/plain` (or `application/pkcs10`), with Basic auth. A missing or other content type gives `400 Invalid Request Body`.
   - If `Accept` is missing, `*/*` or `application/json`, the response is JSON: `{"signedCert":"<b64 DER>","ca0":"<b64 DER>","ca1":…}`. With a root CA, only `signedCert` and `ca0` are present; `caN` is the chain from the issuer upward.
   - If `Accept` is `application/xml`, the response is `<enrollment><signedCert>…</signedCert><ca>…</ca>…</enrollment>`.
   - It never returns PKCS#12. Server-side key generation is a separate endpoint: `GET /Marti/api/tls/makeClientKeyStore[/v2]?cn=&clientUid=&password=`, which returns `application/x-pkcs12`. TAK Server 5.9 writes a legacy RC2-40-CBC PKCS#12; OpenSSL 3/4 needs `openssl pkcs12 -legacy` to read it.
   - The v1 `/tls/signClient` is deprecated upstream and not implemented by otak-server.
4. The client stores the key, the signed cert and the CA chain, then connects to 8089 with mTLS. Register the certificate fingerprint with the server user before the first connection.
5. Optionally, the client fetches `GET /Marti/api/tls/profile/enrollment?clientUid=` (a zip data package, or `204`) and applies it.

On 8446 these endpoints need no client certificate (`ROLE_NO_CLIENT_CERT`): `tls/config`, `tls/signClient[/v2]`, `tls/makeClientKeyStore[/v2]`, `tls/profile/enrollment` and `tls/profile/tool/**`. Basic auth must be enabled on that connector (`allowBasicAuth="true"`, default `false`). The server must also have `<certificateSigning CA="TAKServer">` with a signing keystore; the example `CoreConfig` ships it commented out.

*Verified live* against TAK Server 5.9 RELEASE24 on 2026-12-11: [certificate enrollment research](https://github.com/OpenHATOS/otakrs/wiki/Research-Certificate-Enrollment). Machine-readable form: [`marti-api.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/openapi/marti-api.yaml).

## otakrs server rules
- The CA lives in `otak-server` storage. The CA key is encrypted at rest. The default certificate validity is 365 days.
- The certificate CN must equal the authenticated username. The server ignores any CN in the CSR.
- Clients may re-enroll before expiry. Revocation is a CRL served at `/Marti/api/tls/crl` (M8).
