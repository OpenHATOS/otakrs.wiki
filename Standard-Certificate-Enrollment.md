# Standard: Certificate Enrollment

Enrollment is how ATAK, iTAK and otakrs clients get a client certificate using a username and password.

## Flow
1. The client calls `GET https://<host>:8446/Marti/api/tls/config` with HTTP Basic auth. The response is XML:
   ```xml
   <certificateConfig validityDays="365">
     <nameEntries><nameEntry name="O" value="TAK"/><nameEntry name="OU" value="TAK"/></nameEntries>
   </certificateConfig>
   ```
2. The client generates a key pair (RSA-2048 for broad compatibility; P-256 may be offered) and a PKCS#10 CSR. The CSR subject is `CN=<username>` plus the `nameEntries`.
3. `POST https://<host>:8446/Marti/api/tls/signClient/v2?clientUid=<uid>&version=<app-version>`. The body is the CSR in base64 PEM form, with Basic auth.
   - If `Accept` is missing, `*/*` or `application/json`, the response is JSON: `{"signedCert":"<b64 DER>","ca0":"<b64 DER>","ca1":…}`.
   - If `Accept` is `application/xml`, the response is `<enrollment><signedCert>…</signedCert><ca>…</ca>…</enrollment>`.
   - It never returns PKCS#12. Server-side key generation is a separate endpoint: `GET /Marti/api/tls/makeClientKeyStore[/v2]?cn=&clientUid=&password=`, which returns `application/x-pkcs12`.
   - The v1 `/tls/signClient` is deprecated upstream and not implemented by otak-server.
4. The client stores the key, the signed cert and the CA chain, then connects to 8089 with mTLS.
5. Optionally, the client fetches `GET /Marti/api/tls/profile/enrollment?clientUid=` (a zip data package, or `204`) and applies it.

On 8446 these endpoints need no client certificate (`ROLE_NO_CLIENT_CERT`): `tls/config`, `tls/signClient[/v2]`, `tls/makeClientKeyStore[/v2]`, `tls/profile/enrollment` and `tls/profile/tool/**`.

*Verified* against TAK Server 5.9 `CertManagerApi` (class analysis). Machine-readable form: [`marti-api.yaml`](https://github.com/OpenHATOS/otakrs/blob/main/api/openapi/marti-api.yaml).

## otakrs server rules
- The CA lives in `otak-server` storage. The CA key is encrypted at rest. The default certificate validity is 365 days.
- The certificate CN must equal the authenticated username. The server ignores any CN in the CSR.
- Clients may re-enroll before expiry. Revocation is a CRL served at `/Marti/api/tls/crl` (M8).
