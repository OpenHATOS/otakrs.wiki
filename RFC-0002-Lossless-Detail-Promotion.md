# RFC-0002: Lossless promotion of CoT detail elements

*Status:* Accepted · [discussion #173](https://github.com/OpenHATOS/otakrs/discussions/173) · [ADR-0014](ADR-0014-Lossless-Detail-Promotion) · *Author:* OTAKrs · *Date:* 2026-12-12 · [Issue #5](https://github.com/OpenHATOS/otakrs/issues/5)

## Summary

Promote a detail element to a typed protobuf field only when its name occurs exactly once and its attributes and content can be reconstructed. Keep every occurrence of a repeated name in `xmlDetail`, in source order.

## Motivation

A receiver prefers the XML copy when a name appears in both representations. Promoting the first contact and leaving a second contact in XML therefore loses the first contact.

## Design

Count occurrences of each of the six candidate names before testing eligibility. Include elements that cannot themselves be promoted. Apply the [v1 mapping](Standard-TAK-Protocol-v1) only to unique candidates. Leave an element in XML if conversion would discard content, unknown attributes, an explicit empty string, numeric presence or the spelling of a number. Do not normalize the XML fallback by sorting or deduplicating it.

For example, given `<contact callsign="A"/><note/><contact callsign="B"/>`, the complete sequence goes into `xmlDetail`. The typed contact field is absent. The same applies if only the second contact has an extra attribute. A unique, independently representable group can still use its typed field.

On input, retain all XML occurrences and ignore a colliding typed field. Emit other typed elements in schema order before the XML sequence. This preserves the order of the fallback elements, not the position of promoted elements among them.

## Alternatives

First-wins and last-wins discard data. Mixing typed and XML occurrences loses data on receivers that implement XML precedence. Disabling all promotion would also affect unrelated, representable elements.

## Security considerations

Track occurrence counts only for the six known names. Apply existing event and frame size limits to the complete input and output, including fallback XML.

## Interop impact

No schema or field-number changes. Test repeated names, mixed eligibility, nonadjacent duplicates, explicit zero versus absent numeric attributes and inbound typed/XML collisions. Label generated examples separately from product captures.

## Unresolved questions

The sender policy is agreed. Product-specific behavior still needs independent verification; the example above is synthetic, not a product capture.
