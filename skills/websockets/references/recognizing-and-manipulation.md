# Recognizing WebSockets and manipulating traffic

## Spotting a WebSocket
- URL scheme `wss://` (TLS, use this) or `ws://`. Opened by an HTTP handshake:
  `GET /chat HTTP/1.1` + `Upgrade: websocket` + `Connection: keep-alive, Upgrade` + `Sec-WebSocket-Key:
  <base64 random>` + `Sec-WebSocket-Version: 13` + `Cookie: session=...`, answered by `101 Switching
  Protocols`. (Sec-WebSocket-Key is an anti-caching random value, NOT authentication.)
- Find it: Burp Proxy "WebSockets history" tab; browser DevTools Network -> the 101 request -> Messages/
  Frames; `wscat -c wss://...`. Socket.IO shows `?EIO=4&transport=websocket` and engine.io framing.
- What it carries: JSON (or binary) messages for chat, live updates, collaborative edits, trading feeds.

## Manipulating messages (Burp / wscat / page JS)
- Intercept + modify: Burp Proxy intercepts WS messages (configure client->server vs server->client in
  settings); edit and Forward.
- Replay + generate: Burp Repeater - send a message over and over, craft new messages in either
  direction, view the connection's message history, edit-and-resend.
- In-browser: `var ws=new WebSocket('wss://host/chat'); ws.onopen=()=>ws.send(JSON.stringify({...}));
  ws.onmessage=e=>...` lets you drive the socket from the page console or an exploit page.

## Manipulating the handshake
Sometimes you must tamper the handshake itself (reach more surface, re-establish a dropped connection,
refresh stale tokens). Burp Repeater's WebSocket wizard (pencil icon) can attach to / clone / reconnect a
socket and shows the full handshake request to edit before connecting. Edit headers like
`X-Forwarded-For`, the `Cookie`/session, custom app headers, or the `Origin`.

## What to look for
- A message rendered into HTML for another user -> XSS over WS.
- A message that triggers a server action -> CSRF/authz target.
- The init command (`READY`, `subscribe`, a Socket.IO event) and what the server returns (history,
  account data) -> CSWSH exfil target.
- A handshake authenticated only by a cookie, no CSRF token, Origin unvalidated -> CSWSH.
- A handshake that trusts `X-Forwarded-For` or a custom header for a security decision.

## Mental model
Treat the socket as untrusted input in BOTH directions, and treat the handshake as a CSRF-able HTTP
request the browser sends with the victim's cookies. Everything below follows from those two.
