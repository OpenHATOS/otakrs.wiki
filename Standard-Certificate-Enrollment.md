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
   - The default response is JSON: `{"signedCert":"<b64 DER>","ca0":"<b64 DER>","ca1":…}`.
   - With `Accept: application/x-pkcs12`, the response is a PKCS#12 truststore.
4. The client stores the key, the signed cert and the CA chain, then connects to 8089 with mTLS.

## otakrs server rules
- The CA lives in `otak-server` storage. The CA key is encrypted at rest. The default certificate validity is 365 days.
- The certificate CN must equal the authenticated username. The server ignores any CN in the CSR.
- Clients may re-enroll before expiry. Revocation is a CRL served at `/Marti/api/tls/crl` (M8).
