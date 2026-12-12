# Interop Testing

Use the [Characterization Testing plan](Characterization-Testing) to turn observed peer behavior into offline replay cases and milestone evidence.

## Evidence

Record the product and version, scenario, method, fixture or run link, and outcome for each compatibility claim. Use the following evidence labels.

| Label | Evidence |
|---|---|
| Source inspection | A schema, specification or implementation reference |
| Generated vector | Independently produced test bytes with generator name, version and input |
| Product capture | Sanitized, redistributable output from a named product and version |
| Implementation result | A passing test run or repeatable manual check for a specific otakrs commit and product version |

Keep public fixtures in `testdata/cot/`, `testdata/proto/` and `testdata/marti/`. Record provenance in the corresponding README. Use a controlled test network and synthetic identities. Exclude credentials, real locations, raw captures and restricted upstream material from Git.

## Milestone matrix

| Milestone | Peer | Expected evidence |
|---|---|---|
| M0 | ATAK-CIV and TAK Server | Golden vectors for the supported CoT, protobuf and framing cases. Label generated substitutes and list missing capture coverage. |
| M1 | GoATAK | CI exercises CLI send, listen, negotiation and ping over TCP and TLS against a pinned container digest. |
| M1 | ATAK-CIV | Record the Android app version and exercise mesh exchange on a test network. |
| M2 | Official Java TAK Server | Record the server version. Verify enrollment on 8446 and mTLS streaming on 8089. |
| M3 | ATAK-CIV | Record native enrollment, two-way SA with the CLI, data-package round trip, reconnect and group isolation. |
| M3 | iTAK | Record the app and iOS versions, enrollment method, connect and two-way SA separately from ATAK. |
| M3 | WinTAK | Record the app and Windows versions, enrollment method, connect and two-way SA separately from ATAK. |
| M4 | ATAK-CIV | Confirm the TUI shows live contacts. Exercise GeoChat when it ships. |
| M5 | ATAK-CIV | Confirm the GUI shows live units and verify marker create/delete as those features ship. |
| M6 | WebTAK and otak-wasm | Record each client and server combination. Verify login and live CoT. Test QR onboarding and connection packages against otak-server. |
| M8 | ATAK-CIV and official TAK Server | Record mission sync and federation results separately. |

## M5 Iced live units against TAK Server 5.9 (2026-12-12)

`otak-map` connected to 8089 with the synthetic client certificate, negotiated v1, sent a self marker and displayed relayed units. Two synthetic positions showed as blue markers with `ALPHA-1` and `BRAVO-2` in the header. A third unit with a 12 s stale time disappeared after expiry while the others remained. An iced damage-grouping abort ([#174](https://github.com/OpenHATOS/otakrs/issues/174)) was fixed by a vendored `iced_graphics` patch using `f32::total_cmp`.

## M5 GeoChat against TAK Server 5.9 (2026-12-12)

`otak chat` sent a `GeoChat` event (`b-t-f`) through 8089; `otak-map` showed it in the chat panel with an unread badge, and a direct message addressed to the GUI UID was accepted while an unrelated room was ignored. A second client (`otak chat --watch`, callsign `WATCHER`) received the GUI-sent `gui send test` relayed by the server, confirming both directions. Duplicate suppression and room filtering are covered by unit tests.

Synthetic keystrokes could not be injected into the Iced window in the headless Weston session because no window manager assigns X keyboard focus; the send path was exercised through `send_event` with the same builder and TAK configuration.

## M5 contacts and groups (2026-12-12)

`otak-map` parsed `__group` names from three synthetic SA events: two `ALPHA-1` units in `Blue` and `Cyan`, and `BRAVO-2` in `Cyan`. The contacts panel listed the groups, showed UID suffixes for the duplicate callsigns, and selecting `BRAVO-2` opened its chat panel and highlighted its marker. Membership changes follow the live prune. Direct-message unread is attributed to the sender UID: a direct message to the GUI from `UNIT-A` showed `ALPHA-1 (1)` in the contacts list, and selecting that contact cleared only its unread count. The panel shows only that peer’s history, its close button hides the panel, and pruning the selected unit resets the conversation to `All`. TAK Server does not route a direct `GeoChat` to a UID without a connected client. WinTAK group behavior is not verified.

## WinTAK-CIV under Wine (2026-12-12)

A disposable Wine 11.22 prefix (`~/.cache/wintak-prefix`, x64) installed .NET Framework 4.8 with `winetricks` and WinTAK-CIV 5.9.0.139 from the local MSI, using the native `mscoree` override. WinTAK starts and draws its shell: title bar, menu, filter control and `TAK Network Status` footer. The map surface stays blank; D3D9 reports a 1x1 swapchain and GDI presentation, and the ArcGIS map never initialises with either DXVK or WineD3D on llvmpipe. This environment is not sufficient for WinTAK interoperability scenarios. A Windows host or VM with the stock MSI is required. No proprietary files are committed; the prefix is disposable and outside the repository.

## M1 CLI result against TAK Server 5.9 (2026-12-12)

`otak send` over 8089 with the synthetic certificate completed the v1 handshake and the server stored the v1 event with typed detail intact.

```sh
otak send --to 127.0.0.1:8089 --server-name takserver \
  --ca ca.pem --cert admin.pem --key admin.pem --xml cli_position.xml
curl -k --cert admin.pem --key admin.pem \
  https://127.0.0.1:8443/Marti/api/cot/xml/otakrs-cli-1
```

Readback contained `<contact callsign="OTAK-CLI"/>`, `<__group name="Cyan" role="Team Member"/>`, `<status battery="77"/>` and `<takv .../>`. The synthetic UID and callsign identify the test. GoATAK and ATAK-CIV rows remain open.

An immediate close can discard the frame before the server consumes it; the CLI waits 300 ms when no `--wait` window is requested.

These are planned checks. Official TAK Server 5.9 and ATAK-CIV 5.9.0.4 are available for local testing. Keep the official server lane local until a permitted source for CI and its access controls are established. Record scheduled runs only once that lane is operational.

## Capturing golden vectors

Capture from controlled test sessions. Save the smallest redistributable sample that reproduces the behavior. Retain the complete transport frame when testing framing and the extracted payload when testing conversion. For Marti, save the relevant method, path, status and sanitized response. Record whether sanitization changed wire bytes.
