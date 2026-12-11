# Standard: Stream Negotiation & Keepalive

## Handshake
1. The client connects. Both sides start in **v0**.
2. The server may send one `t-x-takp-v`, and at most once per connection:
   ```xml
   <event version="2.0" uid="<server-uid>" type="t-x-takp-v" how="m-g" ...>
     <point lat="0" lon="0" hae="0" ce="999999" le="999999"/>
     <detail><TakControl><TakProtocolSupport version="1"/></TakControl></detail>
   </event>
   ```
3. A client that wants v1 sends `t-x-takp-q` with `<detail><TakControl><TakRequest version="1"/></TakControl></detail>`.
4. The server replies `t-x-takp-r` with `<detail><TakControl><TakResponse status="true"/></TakControl></detail>`. The reply is written **in v0**. Both sides switch to v1 immediately after it.
5. If the response is `status="false"`, or no `takp-v` ever arrives, the connection stays on v0.

Rules:
- A client that sends version V must be able to decode version V.
- Every implementation must decode v0.
- A second `takp-v` is ignored.

## Keepalive
- The client sends a ping every 15–30 s: `type="t-x-c-t"`, `uid="<client-uid>-ping"`, `how="h-g-i-g-o"`.
- The server replies `t-x-c-t-r`.
- Either side may close the connection after **60 s** with no traffic.
- The server must not relay pings to other clients.

## Implementation
The negotiation is a sans-IO state machine in `otak-proto::negotiate`: `ClientNegotiator`, `ServerNegotiator` and `NegotiationStep`. See [Plan-M0-Core-Protocol](Plan-M0-Core-Protocol), Task 8.
