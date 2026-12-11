# Interop Testing

## Layers
1. **Golden vectors.** `testdata/cot/*.xml`, `testdata/proto/*.bin` and `testdata/marti/*` are captured from real products. Every codec and API test runs against them. Each file records where it came from in `testdata/**/README.md`: product, version and capture method.
2. **GoATAK in CI.** The `ghcr.io/kdudkov/goatak_server` container runs as a service in GitHub Actions. CLI integration tests run send, listen, negotiate and ping over TCP and TLS.
3. **Official TAK Server (weekly / manual).** The TAK Server 5.9 hardened Docker bundle is in the local `tak-gov/` folder. It cannot be redistributed, so CI will pull it from a private registry (not set up yet). Locally, build it from `tak-gov/takserver-docker-hardened-5.9-RELEASE-24.zip`. The LDAP add-on (`takserver-ldap-5.9-RELEASE-24.zip`) gives a ready-made LDAP fixture with test users. Tests: enrollment on 8446, the mTLS stream on 8089, a data package round trip and mission sync (M8).
4. **ATAK manual checklist** for each server milestone, on an Android emulator or device. Use ATAK-CIV 5.9.0.4 from `tak-gov/` or the Play Store. WebTAK 4.10 (`tak-gov/webtak-core-v4.10.2.zip`) can also be served against otak-server in M6.

## ATAK checklist (M3+)
- [ ] Scan the QR code from `/otak/api/v1/enrollment-tokens/{id}/qr.svg`. ATAK enrolls and connects (green indicator).
- [ ] ATAK self-SA appears in `otak listen` and in the TUI/GUI.
- [ ] A marker placed in the otakrs GUI appears in ATAK, and ATAK's delete removes it.
- [ ] GeoChat works in both directions (All Chat Rooms and direct).
- [ ] Send a data package from ATAK to an otakrs client and back.
- [ ] Kill the server: ATAK shows a disconnect and reconnects when the server returns.
- [ ] Group filtering: a user in group Cyan does not see a user in group Red.

## Capturing golden vectors
- **Mesh:** run `tcpdump -i any -w mesh.pcap udp port 6969 or udp port 17012`, then extract the UDP payloads. Strip `BF 01 BF` to get `.bin` files; `BF 00 BF` frames give `.xml` files.
- **TAK Server stream:** use `otak probe --dump` (M1). It records decoded frames to a directory.
- **Marti:** use `curl --cert … --key … https://host:8443/Marti/api/...`. Redact hostnames and UIDs before committing.
