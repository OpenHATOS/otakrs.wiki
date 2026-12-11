# ADR-0007: The server listens on the standard TAK ports

*Status:* Accepted · *Date:* 2026-12-11

## Context
ATAK, iTAK and WinTAK assume 8089, 8443 and 8446 in connection packages and QR enrollment.

## Decision
Defaults: 8089 TLS stream, 8443 Marti/web, 8446 enrollment, 8087 plain TCP (disabled), 9000/9001 federation (M8). All are configurable.

## Consequences
+ Stock clients work without changes.
- 8443 can clash with other services. Container and Helm defaults map it explicitly.
