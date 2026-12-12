# Research: TAK capture lab

*Status:* TAK Server side established; ATAK capture blocked · *Date:* 2026-12-11 · *Spike:* [#3](https://github.com/OpenHATOS/otakrs/issues/3) · *Tracker:* [#21](https://github.com/OpenHATOS/otakrs/issues/21)

## Result

A pinned TAK Server 5.9 RELEASE24 runs locally on an isolated podman network with a synthetic CA. The Marti API answers on 8443 with a client certificate, and a synthetic CoT position report sent to the TLS stream on 8089 is stored and returned by `GET /Marti/api/cot/xml/otakrs-lab-1`.

ATAK-CIV 5.9.0.4 is present locally but was not booted: there is no Android device or emulator on this host (`adb devices` empty, no `emulator` binary). The ATAK baseline is an access blocker for [#12](https://github.com/OpenHATOS/otakrs/issues/12); the server-side evidence below is still usable for [#11](https://github.com/OpenHATOS/otakrs/issues/11) and the later server API work.

## Provenance

| Item | Value |
|---|---|
| TAK Server package | `tak-gov/takserver-docker-hardened-5.9-RELEASE-24.zip`, sha256 `4cf4271bb8040c117c862e01cfd7ba0bb739f14b12de5bf548c5309b2f7ecfc5` |
| TAK Server version | `5.9-RELEASE-24` (`tak/version.txt`); `/Marti/api/version` returns `5.9-RELEASE-24-HEAD` |
| ATAK package | `tak-gov/ATAK-5.9.0.4-b0a0326-civ-release.apk`, sha256 `be44ebe40a4199a387cf5f6ce68f717b338a32b98a50eed77389e2de1a4da10a` (not run) |
| Container runtime | podman 6.2.1, rootless, overlay; Docker CLI is emulated |
| CA image | `localhost/ca-setup-hardened:latest` `93584b036b50`, base `registry.access.redhat.com/ubi10/ubi:10.0` + temurin-25-jdk |
| Server image | `localhost/takserver-hardened:latest` `5bd0cf117a53`, base `docker.io/library/eclipse-temurin:25.0.5.1_2-jdk-ubi10-minimal` |
| Database image | `localhost/tak-database-hardened:latest` `d758ffad3d39`, base `registry.access.redhat.com/ubi10/ubi:10.2`, PostgreSQL 18 |
| CA | Synthetic `OTAKRS-TEST-CA`, `C=US/ST=VA/L=TESTVILLE/O=TAK/OU=OTAKRS`; CA MD5 `02:1A:73:1D:06:14:D2:F3:53:98:B1:2A:C7:7B:A7:0F` |
| Lab client | `CN=user`, MD5 `CE:C0:9B:19:B8:F8:21:17:C5:DE:AA:2C:00:EC:D4:A9` |
| Lab admin | `CN=admin`, fingerprint added with `UserManager.jar`, role `ROLE_ADMIN` |
| Network | podman network `takserver-net`, `172.28.0.0/16`; host ports 8089/8443/8444/8446 |

No official capture, real location or real credential is included.

## Build and run

The hardened README commands assume Docker; podman works with the names below. Run from the unzipped package root.

```sh
# Synthetic CA (one run).
podman build -t ca-setup-hardened \
  --build-arg ARG_CA_NAME=OTAKRS-TEST-CA --build-arg ARG_STATE=VA \
  --build-arg ARG_CITY=TESTVILLE --build-arg ARG_ORGANIZATIONAL_UNIT=OTAKRS \
  -f docker/Dockerfile.ca .
podman run --name ca-setup-hardened -d localhost/ca-setup-hardened

# Database and server images.
podman build -t tak-database-hardened -f docker/Dockerfile.hardened-takserver-db .
podman build -t takserver-hardened -f docker/Dockerfile.hardened-takserver .

# Copy the server certs out of the CA container.
mkdir -p tak/certs/files
for f in takserver.jks truststore-root.jks fed-truststore.jks admin.pem config-takserver.cfg; do
  podman cp ca-setup-hardened:/tak/certs/files/$f tak/certs/files/
done

# CoreConfig.xml: copy CoreConfig.example.xml and set the DB password.
# The lab uses the synthetic password "otakrs-lab".
sed 's/password=""/password="otakrs-lab"/' tak/CoreConfig.example.xml > /tmp/taklab/CoreConfig.xml

# Network and database. envpass makes the DB setup set the same password.
podman network create takserver-net --subnet=172.28.0.0/16
podman run --name tak-database-hardened --network takserver-net \
  --network-alias tak-database -e envpass=otakrs-lab -d -p 5432:5432 \
  localhost/tak-database-hardened

# Server. :Z is required on an SELinux host or the container cannot read CoreConfig.
podman run --name takserver-hardened --network takserver-net \
  -v /tmp/taklab/CoreConfig.xml:/opt/tak/CoreConfig.xml:ro,Z \
  -p 8089:8089 -p 8443:8443 -p 8444:8444 -p 8446:8446 \
  -d localhost/takserver-hardened

# Add the synthetic admin.
FP=$(podman exec ca-setup-hardened sh -c \
  "openssl x509 -noout -fingerprint -md5 -inform pem -in /tak/certs/files/admin.pem" | sed 's/.*=//')
podman exec takserver-hardened java -jar /opt/tak/utils/UserManager.jar usermod -A -f "$FP" admin
```

The first DB start failed with `SCRAM-based authentication, but the password is an empty string` because `CoreConfig.example.xml` has `password=""`. `envpass` fixes both the role password and the example config. Without `:Z` the server's config profile failed with `Error accessing CoreConfig from config service` because the bind-mounted file was unreadable under SELinux.

## Captured contract fixtures (2026-12-12)

Recreated `taklab-db` and `taklab-server` from the existing images with every published port bound to `127.0.0.1`, added the synthetic admin certificate, captured, and stopped them. The 8089 TLS stream produced:

- the greeting on connect (`t-x-takp-v` offering version 1, plus `TakServerVersionInfo`),
- `t-x-takp-r status="true"` after a version-1 request and `status="false"` after a version-2 request,
- one relayed position frame in v1 on a second negotiated connection.

Sanitized files are in `testdata/proto/`; `crates/otak-proto/tests/characterization.rs` replays them. ATAK-CIV capture is still blocked by the missing Android runtime (#3).

## Evidence

**API version (client cert on 8443):**

```sh
curl -k --cert user.pem --key user.pem https://localhost:8443/Marti/api/version
# 5.9-RELEASE-24-HEAD
```

Without a client certificate, 8443 rejects the TLS handshake (`certificate required`). On 8446, `/Marti/api/version` returns the 403 login page, which is expected for the session-authenticated connector.

**Synthetic position report** (`/tmp/taklab/position.xml`, sha256 `d08c2e7f4a6cc085b61b0ac3fee3c4397d187618ecfa6e84ad6436de9dbff91d`):

```xml
<event version="2.0" uid="otakrs-lab-1" type="a-f-G-U-C" time="2026-12-11T21:48:03.063Z" start="2026-12-11T21:48:03.063Z" stale="2026-12-11T21:53:02.000Z" how="m-g">
  <point lat="38.000000" lon="-77.000000" hae="9999999.0" ce="9999999.0" le="9999999.0"/>
  <detail>
    <contact callsign="OTAKRS-LAB"/>
    <__group name="Cyan" role="Team Member"/>
    <takv os="lab" version="synthetic"/>
  </detail>
</event>
```

**Ingest and read-back:**

```sh
timeout 5 openssl s_client -connect localhost:8089 -cert user.pem -key user.pem -quiet < position.xml
curl -k --cert user.pem --key user.pem \
  https://localhost:8443/Marti/api/cot/xml/otakrs-lab-1
```

The API returns the server's echo, including its `_flow-tags_` element:

```xml
<event version='2.0' uid='otakrs-lab-1' type='a-f-G-U-C' ...>
  <point lat='38.0' lon='-77.0' hae='9999999.0000000000' ce='9999999.0' le='9999999.0' />
  ...
  <_flow-tags_ TAK-Server-...="2026-12-11T21:48:03.061Z"/>
</event>
```

This is a product capture from TAK Server 5.9 RELEASE24 with synthetic input. `s_client` exits by timeout because the stream stays open; the event is already stored.

## ATAK access blocker

- `adb devices` lists no device.
- No `emulator` or AVD is installed on the host.
- The APK is available locally, but installing and driving ATAK needs a device or an emulator image, which is outside the current lab.

Recorded for #12: the ATAK baseline is blocked on Android runtime access. Do not substitute a synthetic ATAK result. The server-side flows can still be characterized on this lab.

## Fixture redistribution

- The synthetic position report above contains no real identity or location and can become a fixture after review.
- Do not commit the CA private keys, JKS/P12 files, admin certificate or the `tak-gov/` downloads.
- Server echoes include `_flow-tags_`; sanitize or regenerate them before committing as fixtures.
- The lab password is synthetic and must not be reused anywhere.

## Follow-ups

- [#11](https://github.com/OpenHATOS/otakrs/issues/11): characterize certificate enrollment and the mTLS handoff on this lab.
- [#12](https://github.com/OpenHATOS/otakrs/issues/12): ATAK onboarding, reconnect and group visibility. Blocked on Android runtime access.
- [#16](https://github.com/OpenHATOS/otakrs/issues/16): browser login and `/takproto/1`, after #12.
