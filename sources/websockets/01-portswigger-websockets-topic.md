# Testing for WebSockets security vulnerabilities | PortSwigger

Source URL: https://portswigger.net/web-security/websockets
Scraped: 2026-12-24

---

WebSockets are initiated over HTTP and provide long-lived, bidirectional, asynchronous connections. They carry user actions and sensitive data. Virtually any HTTP web vuln can also arise over WebSockets.

## Manipulating WebSocket traffic (Burp)
- Intercept and modify WS messages (Burp Proxy WebSockets history + Intercept; can configure client->server vs server->client interception).
- Replay and generate new messages (Burp Repeater; send in either direction; view the connection message history; edit-and-resend).
- Manipulate the WS HANDSHAKE (Repeater pencil icon: attach to / clone / reconnect a WebSocket; edit the full handshake request before connecting). Needed to reach more attack surface, re-establish dropped connections, or refresh stale tokens.

## WebSockets security vulnerabilities
Practically any web vuln can arise: user input to the server processed unsafely -> SQLi/XXE; blind vulns may need OAST; attacker data relayed to other users -> XSS or other client-side bugs.

### Manipulating messages to exploit (input-based)
Most input vulns are found by tampering message CONTENTS. Chat example: client sends {"message":"Hello Carlos"}, server relays it and the recipient's browser renders <td>Hello Carlos</td>. Submit {"message":"<img src=1 onerror='alert(1)'>"} for a PoC XSS against the other user. (APPRENTICE lab.)

### Manipulating the handshake to exploit (design flaws)
Some vulns need handshake manipulation: misplaced trust in HTTP headers for security decisions (e.g. X-Forwarded-For), session-handling flaws (the session context of WS messages is set by the handshake's session), and custom HTTP headers as attack surface. (PRACTITIONER lab: e.g. spoof X-Forwarded-For in the handshake to bypass an IP block / gain privilege.)

### Cross-site WebSocket hijacking (CSWSH)
An attacker makes a cross-domain WS connection from a site they control; the app handles it in the victim's session (CSRF on the handshake). Two-way: attacker can send messages AND read responses. Often serious: privileged actions or sensitive-data capture. (See the CSWSH page.)

## Securing a WebSocket connection
Use wss:// (TLS); hard-code the WS endpoint URL (no user-controllable data in it); protect the handshake against CSRF (CSWSH defense); treat received data as untrusted in BOTH directions (prevent SQLi/XSS on server and client).
