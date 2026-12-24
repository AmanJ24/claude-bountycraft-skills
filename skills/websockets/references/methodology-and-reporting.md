# WebSockets methodology and reporting

## End-to-end methodology
1. Find the socket + message format (Burp WS history / DevTools / wscat); note the init command and what
   the server returns.
2. Tamper MESSAGES for injection (XSS to other users, SQLi/XXE/cmd, OAST for blind).
3. Tamper the HANDSHAKE for header/session/custom-header trust (X-Forwarded-For, etc.).
4. Test CSWSH: cookie-only + no token + Origin unvalidated? Open the wss from a foreign origin; build an
   attacker page that sends the init command and exfiltrates onmessage; deliver to the victim.
5. Framework/transport: Socket.IO (events, SSPP), STOMP/MQTT/AMQP injection, WS race conditions (WS Turbo
   Intruder), DoS (bounded PoC).
6. Prove impact on an authorized target only.

## Driveability notes (labs / self-eval)
- Manipulate-messages (XSS via WS) and manipulate-handshake (X-Forwarded-For) are driveable by opening the
  WS / editing the handshake directly - no victim needed.
- CSWSH labs typically need a Burp COLLABORATOR URL for OOB exfil AND the exploit-server DELIVER_TO_VICTIM
  (victim bot). You can PROVE the CSWSH mechanism on your own session (open the wss from a foreign origin,
  send the init command, read your own history), but the green banner needs Collaborator + the victim bot.

## Reporting
- Message injection: the exact message, the sink firing (XSS for another user; SQL/OAST evidence), impact.
- Handshake abuse: the tampered handshake and the privilege/access gained.
- CSWSH: show the handshake is cookie-only with no CSRF token and no Origin validation; show an attacker-
  origin page opening the socket in the victim's session; show the two-way impact (exfiltrated chat
  history/credentials, or an action performed as the victim). Note you used only your own accounts / the
  lab victim, never a real user.
- Severity in impact terms: account takeover, cross-user XSS, data theft, RCE (SSPP/STOMP), DoS - not
  "WebSocket misconfiguration".

## Fixes to recommend
- Use `wss://`; hard-code the endpoint URL (no user-controllable data in it).
- Protect the handshake against CSRF (a token / unpredictable value) AND validate the `Origin` header
  against a strict allowlist (not denylist/substring/wildcard; do not leave Gorilla `CheckOrigin` returning
  true). Use `SameSite` cookies; re-validate sessions on long connections; close sockets on logout.
- Treat all messages as untrusted in BOTH directions: validate structure (JSON schema + allowlist),
  encode output to prevent XSS, parameterize queries, use `JSON.parse` not `eval`; per-action
  authorization (a connection is not unlimited access); nonce/timestamp to stop replay.
- DoS: connection + per-user/IP limits, `maxPayload` (<=64KB), rate limiting, idle timeouts, heartbeats,
  backpressure; disable `permessage-deflate` unless needed.
- Keep WS libraries patched; log handshake/authz/violation events (HTTP logs miss message traffic).
