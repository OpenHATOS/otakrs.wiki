# ADR-0014: Keep repeated detail elements together in XML

*Status:* Accepted · *Date:* 2026-12-12 · [RFC-0002](RFC-0002-Lossless-Detail-Promotion) · [discussion #173](https://github.com/OpenHATOS/otakrs/discussions/173)

## Context

A receiver ignores a typed field when XML also contains that name. Splitting duplicates between the two representations can silently discard data.

## Decision

Count candidate names before checking eligibility. Promote only unique, losslessly representable elements. Keep all other elements in source order in XML. See [TAK v1](Standard-TAK-Protocol-v1).

## Consequences

A repeated name never uses a typed field, even if only one occurrence would qualify. This can increase message size but does not change the schema or receiver precedence.
