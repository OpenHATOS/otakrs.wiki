# ADR-0009: Packaging tool for each format

*Status:* Accepted · *Date:* 2026-12-11

## Context
Required formats: CLI, TUI and GUI as Flatpak, AppImage, deb, rpm, containers and binstall. The server as container, Helm, Compose, deb and rpm.

## Decision
`dist` (formerly cargo-dist, for tarballs + `[package.metadata.binstall]`), cargo-deb, cargo-generate-rpm, flatpak-builder + flatpak-cargo-generator, linuxdeploy (AppImage), docker buildx (static musl on distroless, amd64 and arm64), a Helm chart in `packaging/helm/otak-server`. Build the Linux formats in GitHub Actions as each channel ships. M1 must name the owner of versioning, tags and GitHub Release creation. The proposed split uses release-plz for versions and changelogs and dist for CLI archives. Confirm the release handoff in the M1 plan. See [Packaging-Guide](Packaging-Guide).

## Consequences
+ The standard tool for each ecosystem.
- Several tools to maintain. A planned `xtask dist` entry point will wrap the packaging commands.
