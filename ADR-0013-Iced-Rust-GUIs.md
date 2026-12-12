# ADR-0013: Use Iced for every Rust GUI

*Status:* Accepted · *Date:* 2026-12-11 · *Supersedes:* [ADR-0008](ADR-0008-GUI-egui-walkers) · *Tracking:* [#162](https://github.com/OpenHATOS/otakrs/issues/162)

## Context

The desktop prototype in `apps/otak-map` already uses Iced for shared pins, lines, polygons and cached OpenStreetMap tiles. Starting another frontend would split the map and interaction work across two toolkits.

## Decision

Use [Iced](https://iced.rs/) for every Rust graphical interface, including desktop windows, admin and plugin views, and any browser UI rendered by Rust. Extend the existing map app for M5 and M10. The planned name `otak-gui` does not designate a second client.

## Consequences

- Keep protocol, transport, storage and shared client state independent of Iced. The CLI, TUI, headless server and callable Wasm SDK do not need a GUI dependency.
- Preserve [ADR-0012](ADR-0012-TAK-Compatible-Web-Auth-and-Stream) for browser sessions and streaming. External WebTAK clients do not need to change.
- Preserve drawing sync, reconnect, restart and offline tile behavior. Verify keyboard access, scaling and packaging on supported platforms. Track integration in [#106](https://github.com/OpenHATOS/otakrs/issues/106) and evidence in [#108](https://github.com/OpenHATOS/otakrs/issues/108).
