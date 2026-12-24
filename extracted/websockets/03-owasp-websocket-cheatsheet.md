# Extraction: OWASP - WebSocket Security Cheat Sheet (defenses = tests)

- Vuln type / sub-variant: Defensive reference enumerating the WS attack classes: CSWSH, auth bypass (no built-in auth), injection (XSS/SQLi/cmd via messages), DoS (connection exhaustion), monitoring gaps.
- Target type: any WS server; framework-specific notes (Node ws, Django Channels, Spring, Go Gorilla).
- Recon signal (inverted controls): no Origin allowlist on the handshake; token in the URL query string; no per-action authz; no message size/rate limits; ws:// in use.
- Root cause: WS has no built-in auth and the browser auto-sends cookies on the handshake; messages are untrusted; persistent connections add DoS surface.
- Exploitation-relevant (tests): CSWSH (connect from an unauthorized Origin - browsers set Origin and JS can't override it, so a server that doesn't validate it is vulnerable); auth bypass (connect without creds); message injection (XSS/SQLi/cmd payloads; use JSON.parse not eval); DoS (connection flooding, message flooding, oversized frames, backpressure); service tunneling (VNC/FTP/SSH + XSS reaches them); replay (no nonce/timestamp).
- Bypasses used: Origin denylist/substring/wildcard mistakes; token-in-URL leakage via logs.
- Impact: account takeover (CSWSH), injection, DoS, data exposure.
- Bounty: n/a (reference). Real: Gitpod CSWSH 2023 (insufficient origin validation -> account takeover, GHSA-f53g-frr2-jhpf); Spring STOMP RCE CVE-2018-1270.
- One-line lesson: the defenses invert to a test plan - Origin allowlist, handshake CSRF token, SameSite, per-action authz, input validation + size/rate limits, wss:// ; the big one is Origin validation (CWE-1385 Missing Origin Validation in WebSockets).
- Prevention: wss://; validate Origin against an allowlist on every handshake; CSRF token + SameSite; token in the first message (not URL), re-validate sessions, close on logout; per-action authz; JSON schema + size limits + rate limits; disable permessage-deflate unless needed; log handshake/authz/violations (HTTP logs miss message traffic).
- Source: OWASP Cheat Sheet Series, WebSocket Security Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html
