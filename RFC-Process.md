# RFC Process

Use an RFC for any change that:
- affects the wire format or the [Standards](Standards) pages,
- adds a public API surface (crate API, REST or WS endpoint, CLI contract), or
- is hard to reverse.

Small changes go straight to a PR.

1. Copy the template below to a page named `RFC-NNNN-Short-Title`, with the next free number.
2. Open a GitHub Discussion in [General](https://github.com/OpenHATOS/otakrs/discussions/categories/general) until the RFCs category is available that links to the page, for comments.
3. The maintainers set the status to **Accepted**, **Rejected** or **Withdrawn**. An accepted RFC produces one or more [ADRs](Architecture-Decision-Records). Standards pages that it changes are updated in the same change.

| RFC | Title | Status |
|---|---|---|
| [0001](RFC-0001-Web-Client-API) | Web client API (login, enrollment, WS stream) | **Accepted** (revised). See ADR-0012. |
| [0002](RFC-0002-Lossless-Detail-Promotion) | Lossless promotion of CoT detail elements | **Accepted** · [discussion #173](https://github.com/OpenHATOS/otakrs/discussions/173) · [#5](https://github.com/OpenHATOS/otakrs/issues/5) |

## Template
```
# RFC-NNNN: Title
*Status:* Draft · *Author:* · *Date:*
## Summary
## Motivation
## Design
## Alternatives
## Security considerations
## Interop impact
## Unresolved questions
```
