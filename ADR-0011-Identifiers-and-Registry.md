# ADR-0011: App ID `io.github.openhatos.Otak`; publish to GHCR and GitHub Releases

*Status:* Accepted · *Date:* 2026-12-11

## Context
Flatpak and AppStream need a reverse-DNS ID. Containers need a registry. The project owner chose these on 2026-12-11.

## Decision
App ID `io.github.openhatos.Otak`. Images are `ghcr.io/openhatos/otak-server` and `ghcr.io/openhatos/otak` (CLI and TUI). Helm charts are OCI artifacts at `oci://ghcr.io/openhatos/charts`. Binaries, debs, rpms and AppImages are attached to GitHub Releases. The apt and dnf repositories are served from GitHub Pages (M7).

## Consequences
+ No extra infrastructure, and Flathub accepts `io.github.*` IDs.
- We depend on GitHub. Mirrors are possible later.
