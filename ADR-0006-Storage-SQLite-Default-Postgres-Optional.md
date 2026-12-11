# ADR-0006: Storage is SQLite by default; PostgreSQL behind a feature

*Status:* Accepted · *Date:* 2026-12-11

## Context
Targets range from a Raspberry Pi to Kubernetes.

## Decision
`otak-server` uses sqlx with SQLite by default (a single file under `/var/lib/otak`). The `postgres` feature and the Helm chart's default switch to PostgreSQL. Migrations exist for both backends.

## Consequences
+ Zero-dependency single node, and an HA path.
- Two SQL dialects to test. CI runs both.
