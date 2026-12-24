# WebSocket Security Cheat Sheet - OWASP

Source URL: https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html
Scraped: 2026-12-24

---

WebSockets = real-time bidirectional connections (chat, trading, collaboration). Security differs from HTTP: CSWSH, authentication bypass (no built-in auth), injection (XSS/SQLi/cmd via messages), DoS (connection exhaustion), monitoring gaps (HTTP logs only capture the upgrade, not message traffic).

Real-world: Gitpod CSWSH (2023, insufficient origin validation -> full account takeover, GHSA-f53g-frr2-jhpf); Spring STOMP RCE CVE-2018-1270.

## Key attack classes (inverted from the defenses)
- CSWSH: browsers include cookies in the handshake; a malicious site opens a WS to your app and gets a live authenticated connection. Defenses (= tests): validate the Origin header on every handshake against an ALLOWLIST (browsers set Origin; JS can't override it; use allowlist not denylist, no wildcards/substring); include CSRF tokens in the handshake; SameSite cookies.
- Authentication bypass: no built-in auth; prefer sending the token in the FIRST message over WSS (not in the URL query string, which leaks to logs); accept only the auth message until validated; close on failure/timeout; rotate tokens on long connections.
- Message-level authorization: a connection != unlimited access; check authz per action (e.g. delete_user requires admin).
- Injection: treat all messages as untrusted input (SQLi/XSS/cmd); validate structure/content with JSON schema + allowlist; size limits (<=64KB); use JSON.parse not eval; magic-number checks for binary; nonces/timestamps to prevent replay.
- Service-tunneling risks: WS can tunnel TCP (VNC/FTP/SSH); XSS then reaches those services.
- DoS: persistent connections -> connection exhaustion; limit total + per-user/IP connections, maxPayload (64KB), rate-limit (~100 msg/min), idle timeouts, ping/pong heartbeats, backpressure.
- Transport: always wss:// ; drop old protocol versions (Hixie-76/hybi-00); disable permessage-deflate unless needed (CRIME/BREACH-style).
- Monitoring: log connection/handshake/authz events (HTTP logs miss message traffic); don't log tokens/PII.

## Testing
Origin validation (connect from unauthorized domain), auth bypass (no creds), message injection (XSS/SQLi/cmd payloads), DoS (connection/message flooding/oversized), session management (expiry/logout). Tools: browser devtools, wscat, custom scripts, OWASP ZAP (WS support). CWE-1385 Missing Origin Validation in WebSockets.
