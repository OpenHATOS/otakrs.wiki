# Research: tak.gov Artifacts

*Date: 2026-12-11.* What the owner's tak.gov downloads contain, and what we learned from them. The files live in the git-ignored `tak-gov/` folder of the repo and are **never** committed or redistributed. This page records facts (field numbers, paths, parameter names, behaviours), not copied content.

## Inventory (42 files, about 9.1 GB)
| Area | Items |
|---|---|
| TAK Server 5.9-RELEASE-24 | `.deb`, `.rpm`, hardened Docker bundle, Federation Hub Docker bundle, LDAP test add-on (Compose + OpenLDAP), plugin SDK jar/pom, GPG key, deb signing policy, configuration and federation guides (PDF) |
| Clients | ATAK-CIV 5.9.0.4 (full and small APK + loadout), WinTAK-CIV 5.9.0 loadout, TAKX 5.8.0 (Linux, Windows, offline SDK, manual), WearTAK 5.8.4, TakTracker 8.4.0, VR-TAK 5.5.1, iTAK gov config |
| Web | WebTAK core 4.10.2, TAKC2 WebTAK plugin |
| Other | TerraTAK 0.10.2 images, PiTAK hardware docs, FEMA and numbers icon sets, TAK Server SDK and Federation Hub SDK (plugin samples), training slide decks and install scripts |

**License:** TAK Server is **GPLv3** (`LICENSE.txt` in the bundle). Per [ADR-0002](ADR-0002-Own-Proto-Definitions), otakrs stays MIT. We reimplement from facts and never vendor these files.

## Findings
### 1. Official protobuf schema (`takserver-protobuf-5.9-RELEASE-24.jar`, 15 `.proto` files)
- **TAK Protocol v1:** `takmessage`, `takcontrol`, `cotevent`, `detail`, `contact`, `group`, `precisionlocation`, `status`, `takv`, `track`. [Standard-TAK-Protocol-v1](Standard-TAK-Protocol-v1) is now verified against them.
- **Differences from what we had:**
  - `TakMessage` adds `submissionTime=3` and `creationTime=4`.
  - `CotEvent` adds `caveat=16` and `releaseableTo=17`.
  - `TakControl` has **no** `contactUid`.
  - The protobuf comments give `999999` as the unknown value for `hae`, `ce` and `le`.
  - `detail.proto` spells out the typed-promotion rules. Receivers prefer `xmlDetail` when both copies are present.
- **Federation v2:** `fig.proto` defines `com.atakmap.FederatedChannel` (gRPC), with event, group, ROL and binary streams, health check and token auth. This is the input for M8.
- **Other:** `streaminginput.proto` (gRPC `InputChannel`), plus `message`, `missionannouncement` and `binarypayload`, which are internal routing envelopes.

### 2. REST surface
443 endpoints. See [Reference-TAK-Server-5.9-Endpoints](Reference-TAK-Server-5.9-Endpoints). The ones we implement are in [Web-Services](Web-Services).

### 3. Enrollment ([Standard-Certificate-Enrollment](Standard-Certificate-Enrollment))
- `signClient/v2` answers in JSON (`signedCert`, `ca0…`) by default, and for `Accept: */*` or `application/json`. It answers in XML `<enrollment>` only for `application/xml`. It never returns PKCS#12.
- PKCS#12 comes from `GET /Marti/api/tls/makeClientKeyStore[/v2]?cn=&clientUid=&password=`, where the server generates the key.
- Endpoints reachable without a client certificate (`ROLE_NO_CLIENT_CERT`): `tls/config`, `tls/signClient[/v2]`, `tls/makeClientKeyStore[/v2]`, `tls/profile/enrollment`, `tls/profile/tool/**`.

### 4. Web clients
- WebTAK 4.10 streams over **`wss://host/takproto/1`**. Each binary WS message is exactly one v1 stream frame (`0xBF` + varint + TakMessage). On the server, `TakProtoWebSocketHandler` binds the socket to the user's groups.
- Web login is an OAuth2 **password grant** at `POST /oauth/token`. It returns a JWT, which the server also sets as the `access_token` cookie (SameSite=Strict). The token is accepted from a Bearer header, the cookie, or (optionally) a query parameter. This led to [ADR-0012](ADR-0012-TAK-Compatible-Web-Auth-and-Stream).

### 5. Data packages ([Standard-Data-Packages](Standard-Data-Packages))
- The sync servlets live under `/Marti/sync/`: `missionupload`, `missionquery`, `content`, `upload`, `search`, `delete` and `missioncreate`.
- `missionupload` is **POST multipart, field `assetfile`**. PUT is rejected.
- The iTAK gov `.pref` uses `connectString0`, `description0`, `enabled0` and `count` in `cot_streams`, plus **un-suffixed** `caLocation`, `caPassword`, `clientPassword` and `certificateLocation` in `com.atakmap.app_preferences`.

### 6. Ports and inputs (`CoreConfig.example.xml`)
- Defaults: TLS input 8089, connectors 8443 (https), **8444** (federation https, federation truststore) and 8446 (enrollment, `clientAuth=false`). Federation server on 9000.
- Commented options: `stcp` 8088, `udp` 8087, multicast proxies (`239.2.3.1:6969`, `224.10.10.1:17012`), and an LDAP-authenticated TLS input on 8090.

### 7. Useful for testing
- The LDAP add-on is a ready-made Compose stack with test users. It can serve as the M8 LDAP fixture.
- The hardened Docker bundle runs TAK Server for the interop tests in [Interop-Testing](Interop-Testing).
- ATAK-CIV 5.9.0.4 is the version for the manual checklist.
