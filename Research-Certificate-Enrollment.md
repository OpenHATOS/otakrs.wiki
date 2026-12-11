# Research: certificate enrollment and mTLS handoff

*Status:* Complete · *Date:* 2026-12-11 · *Spike:* [#11](https://github.com/OpenHATOS/otakrs/issues/11) · *Tracker:* [#23](https://github.com/OpenHATOS/otakrs/issues/23)

## Result

The full enrollment flow works against TAK Server 5.9 RELEASE24 on the [capture lab](Research-TAK-Capture-Lab):

1. `GET /Marti/api/tls/config` with Basic auth on 8446.
2. Build a CSR with `CN=<user>` plus the returned `nameEntries`.
3. `POST /Marti/api/tls/signClient/v2` with `Content-Type: text/plain`; JSON or XML response.
4. Register the new certificate fingerprint with `UserManager.jar`.
5. Connect to TLS 8089 with the signed certificate and key.

A synthetic event sent on 8089 is stored and returned by `GET /Marti/api/cot/xml/otakrs-lab-3`.

## Request results

All requests are against `https://localhost:8446` with Basic auth unless noted. The lab user is `labuser`; the password is synthetic.

| Step | Request | Status | Content-Type | Body |
|---|---|---|---|---|
| Config, no Accept | `GET /Marti/api/tls/config` | 200 | `text/plain;charset=UTF-8` | XML, 279 bytes |
| Config, `Accept: application/json` | same | 200 | `application/json` | XML, 279 bytes (content type follows Accept; body does not) |
| Config, `Accept: application/xml` | same | 200 | `application/xml;charset=UTF-8` | XML, 279 bytes |
| Sign, JSON | `POST /Marti/api/tls/signClient/v2?clientUid=otakrs-lab-3&version=0.1.0`, `Content-Type: text/plain`, `Accept: application/json` | 200 | `application/json` | JSON, 3,539 bytes |
| Sign, XML | same with `Accept: application/xml` | 200 | `application/xml` | XML, 3,546 bytes |
| Server keygen | `GET /Marti/api/tls/makeClientKeyStore/v2?cn=labuser&clientUid=otakrs-lab-2&password=…` | 200 | `application/octet-stream` | PKCS#12, 4,449 bytes |
| No Basic auth | `GET /Marti/api/tls/config` on 8446 | 401 | `text/html` | Angular login page |
| Missing request content type | `POST signClient/v2` with a CSR and no `Content-Type` | 400 | `application/json` | `{"status":"BAD_REQUEST","code":2,"message":"Invalid Request Body"}` |
| CSR with CN only | `POST signClient/v2` with `CN=labuser` | 500 | `application/json` | `signClient returned null`; log: `CSR validation failed` |
| Config with client cert | `GET /Marti/api/tls/config` on 8443 | 403 | none | enrollment endpoints are on the 8446 connector |

`tls/config` body (exact, sha256 `c43491787abea312f981af1056dd639ef43cc5d2bfa74f2e807e8c3f71a80d72`):

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><ns2:certificateConfig xmlns="http://bbn.com/marti/xml/config" xmlns:ns2="com.bbn.marti.config"><nameEntries><nameEntry name="O" value="OTAKRS"/><nameEntry name="OU" value="OTAKRS Lab"/></nameEntries></ns2:certificateConfig>
```

The response has no `validityDays` attribute. Validity comes from `CoreConfig` `<TAKServerCAConfig validityDays="365">`.

## Trust inputs and chain

- CA: `OTAKRS-TEST-CA`, `C=US/ST=VA/L=TESTVILLE/O=TAK/OU=OTAKRS`, self-signed root.
- Server keystore: `/opt/tak/certs/files/takserver.jks`; truststore: `truststore-root.jks`.
- Signing keystore: `/opt/tak/certs/files/intermediate-signing.jks`, alias `ca`, JKS, password `atakatak`. The lab built it from the root CA certificate and `ca-do-not-share.key` because the hardened CA image does not create an intermediate signing keystore.
- `signClient/v2` JSON keys: `signedCert`, `ca0`. `ca0` is the issuing CA; with a root CA there is no `ca1`.
- Signed client certificate: `CN=labuser, OU=OTAKRS Lab, O=OTAKRS`, issuer `OTAKRS-TEST-CA`, serial `37B60BB9`, notBefore `2026-12-11T09:56:14Z`, notAfter `2027-12-11T21:56:14Z`.
- `ca0`: subject and issuer `CN=OTAKRS-TEST-CA` (root). Chain order is leaf then issuer upward.
- `openssl verify -CAfile ca.pem signed.pem` returns `OK`.

The XML response wraps the same values in `<enrollment><signedCert>…</signedCert><ca>…</ca></enrollment>`.

## mTLS result

The signed certificate fingerprint `F6:31:04:E3:BF:C3:60:F9:F1:76:63:00:A8:E3:4E:4F` was registered with:

```sh
podman exec takserver-hardened java -jar /opt/tak/utils/UserManager.jar \
  usermod -f 'F6:31:04:…:4F' labuser
```

A synthetic event (`uid=otakrs-lab-3`, sha256 of the request `e25587a067be67984b55f5790dcb026c692da7b4b81bc2a4460ca1ac686a1dc4`) was sent with:

```sh
timeout 5 openssl s_client -connect localhost:8089 \
  -cert enrolled.pem -key enrolled.pem -quiet < position3.xml
```

`GET /Marti/api/cot/xml/otakrs-lab-3` on 8443 with the lab client cert returns 200 and the server echo with `_flow-tags_`. The TLS handshake reports the expected self-signed CA chain (`verify error:num=19` is the synthetic root, not a failure).

## Required server configuration

The example `CoreConfig.example.xml` is not sufficient for live enrollment:

- The 8446 connector needs `allowBasicAuth="true"`; the schema default is `false` and Basic auth returns 401 without it.
- `<certificateSigning CA="TAKServer">` with `<TAKServerCAConfig keystoreFile="certs/files/intermediate-signing.jks" …>` must be uncommented and populated. Without it, enrollment returns 500.
- The CA keystore must contain the signing private key. A JKS/PKCS#12 containing the root CA key works for the CSR path.
- `certificateConfig` name entries are enforced. A CSR with only `CN=<user>` is rejected; include every returned `nameEntry`.
- The server-side keygen PKCS#12 uses legacy RC2-40-CBC. OpenSSL 3/4 needs `openssl pkcs12 -legacy` to read it.

The DB password and SELinux `:Z` details are on the [capture lab](Research-TAK-Capture-Lab) page.

## Fixtures

Sanitized fixtures attached to #11:

- `tls-config.xml` (sha256 above)
- `sign.json` (public certificates only; sha256 `5c851c903417ca22aca79bd1a7c425ace6c6c361c5d14c13c3173a12cee150c7`)
- `sign.xml` (public certificates only; sha256 `bd840e61a6ae1bc82c4eae7a2f4417902c310692df6e6c6bf3d7ba8589f1f009`)
- `position3.xml` (synthetic event; sha256 above)

Private keys, PKCS#12 files and the `tak-gov/` artifacts are not attached or committed.

## Gaps

- The CSR path was tested with a root CA only. An intermediate chain (`ca1`, `ca2`) is not covered.
- `signClient/v2` v1 fallback was not tested; the standard says v1 is deprecated.
- ATAK-driven enrollment is still blocked by Android runtime access; see #12.
- The server-side keygen path returns a legacy PKCS#12 that current OpenSSL rejects without `-legacy`.

## Reproduction

```sh
# 1. Config. Basic auth on 8446 with allowBasicAuth enabled.
curl -k -u "$USER:$PASS" https://localhost:8446/Marti/api/tls/config

# 2. CSR with the returned name entries.
openssl req -new -newkey rsa:2048 -nodes \
  -subj "/CN=$USER/OU=OTAKRS Lab/O=OTAKRS" \
  -keyout enroll.key -out enroll.csr

# 3. Sign. Content-Type is required.
curl -k -u "$USER:$PASS" -H 'Content-Type: text/plain' -H 'Accept: application/json' \
  --data-binary @enroll.csr \
  "https://localhost:8446/Marti/api/tls/signClient/v2?clientUid=otakrs-lab-3&version=0.1.0"

# 4. Decode signedCert and ca0 from the JSON, then register the fingerprint.
# 5. Connect on 8089 and query the event back on 8443.
```
