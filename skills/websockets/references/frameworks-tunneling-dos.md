# Frameworks, tunneled protocols, race conditions, and DoS

Beyond plain message/handshake/CSWSH, WebSockets carry framework and tunneled-protocol surface (HackTricks).

## Socket.IO / engine.io
- Identify: `?EIO=4&transport=websocket`, engine.io framing, named events. The handshake/heartbeats/events
  differ from raw WS; map them before attacking.
- Server-side prototype pollution via Socket.IO: a Socket.IO event whose payload is merged server-side can
  carry `__proto__`/`constructor.prototype` and pollute Object.prototype (-> privesc/RCE). Send the
  pollution payload in an event and observe polluted behaviour (cross-ref `prototype-pollution`,
  especially the server-side detection + RCE gadgets).

## Tunneled messaging protocols (MQTT, STOMP, AMQP over WS)
A WS can be the transport for a message-queue protocol. Identify the tunneled protocol from its framing
(STOMP CONNECT/SEND/SUBSCRIBE frames, MQTT control packets). Inject into the tunneled protocol's fields:
STOMP header/destination injection, MQTT topic/ACL abuse. Spring's STOMP-over-WS had an RCE
(CVE-2018-1270) via crafted messages.

## WebSocket race conditions
Use the WebSocket Turbo Intruder (Burp extension) to send many frames in a single packet / tightly timed,
reaching the same check-then-act / limit-overrun races as HTTP (cross-ref `race-conditions`). The
persistent connection and lack of per-message rate limits often make WS races easier than HTTP.

## Denial of service
Persistent connections add DoS surface: connection exhaustion (open many sockets, per-user/IP limits
missing), message flooding (no rate limit), oversized frames (no `maxPayload`), a malformed-frame
"Ping of Death", and backpressure/memory exhaustion from a fast producer. Demonstrate with a bounded PoC
on an authorized target only; never run a real outage against a target you do not own.

## Service tunneling
WS can tunnel TCP services (VNC/FTP/SSH); if the app has XSS, the attacker's JS can reach those services
from the victim's browser. Flag tunneling endpoints as extra surface.

## Tooling
wscat (CLI), Burp WebSockets (Proxy/Repeater) + WebSocket Turbo Intruder, Simple Websocket Client
extension, OWASP ZAP (WS support). Keep WS libraries (`ws`, Spring STOMP, Python `websockets`, Gorilla)
patched - several had DoS/RCE CVEs.
