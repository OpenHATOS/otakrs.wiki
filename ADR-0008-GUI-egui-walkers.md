# ADR-0008: The GUI uses eframe/egui with the walkers map

*Status:* Superseded by [ADR-0013](ADR-0013-Iced-Rust-GUIs) · *Date:* 2026-12-11

## Context
We need a native Linux GUI that is easy to Flatpak and can also run in a browser canvas.

## Decision
`otak-gui` uses eframe (wgpu backend) and the `walkers` slippy map (XYZ/OSM tiles, MBTiles offline later). MIL-STD-2525 symbols come from a vendored, licence-compatible SVG set rendered with `resvg`.

## Consequences
+ One codebase for native and web, and no GTK or Qt runtime.
- It does not look native. Accessibility through AccessKit is limited.
