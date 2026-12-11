# ADR-0009: Packaging tool for each format

*Status:* Accepted · *Date:* 2026-12-11

## Context
Required formats: CLI, TUI and GUI as Flatpak, AppImage, deb, rpm, containers and binstall. The server as container, Helm, Compose, deb and rpm.

## Decision
cargo-dist (tarballs + `[package.metadata.binstall]`), cargo-deb, cargo-generate-rpm, flatpak-builder + flatpak-cargo-generator, linuxdeploy (AppImage), docker buildx (static musl on distroless, amd64 and arm64), a Helm chart in `packaging/helm/otak-server`. Everything runs in GitHub Actions on Linux. See [Packaging-Guide](Packaging-Guide).

## Consequences
+ The standard tool for each ecosystem.
- Several tools to maintain. One `xtask dist` entry point wraps them.
