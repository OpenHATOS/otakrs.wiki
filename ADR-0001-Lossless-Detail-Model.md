# ADR-0001: Store `<detail>` as ordered raw elements

*Status:* Accepted · *Date:* 2026-12-11

## Context
ATAK plugins add arbitrary XML under `<detail>`. A server that drops or reorders that XML breaks plugin features for every client that connects to it. Existing Rust crates parse detail into fixed structs and lose the unknown content.

## Decision
`otak_cot::Detail` is a `Vec<Element { name, attrs, inner_xml }>`. `inner_xml` is the verbatim byte slice between the start and end tags. Typed views (`contact()`, `group()` …) are accessor methods, not storage.

## Consequences
+ The server relays unknown content byte-for-byte, and round-trip property tests are simple.
- Typed access parses on every call. That cost is acceptable, and the app layer can cache it.
