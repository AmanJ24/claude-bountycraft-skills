# Message-content and handshake attacks

## Injection via message contents
Most input vulnerabilities over WebSockets are found by tampering the MESSAGE. Whatever an HTTP parameter
could carry, a WS message can too, and server->client relay can hit OTHER users.
- Cross-user XSS (the classic WS bug): a chat message `{"message":"Hello"}` rendered to the recipient as
  `<td>Hello</td>`. Send `{"message":"<img src=1 onerror='alert(1)'>"}` (or an exfil/account-takeover
  payload) and it executes in the other user's browser. No victim URL needed - the next recipient is hit.
  (PortSwigger APPRENTICE "manipulating messages" lab; cross-ref `xss`.)
- SQL injection: a message field that reaches a query - inject `' OR 1=1--`, UNION, etc. (cross-ref `sqli`).
- XXE: a message parsed as XML server-side (cross-ref `xxe`).
- OS command injection: a message field reaching a shell (cross-ref `os-command-injection`).
- Blind: when the result is not reflected, use OAST (Collaborator) - the server makes an outbound request
  if the payload fires.
Send these by intercepting/replaying in Burp, or from a page/wscat. Treat every message field as a
parameter.

## Handshake abuse (design flaws)
Some vulnerabilities are only reachable by tampering the HANDSHAKE, because the WS session context is set
by the handshake:
- Trusted headers: the app trusts `X-Forwarded-For` (or similar) in the handshake for an IP/geo/security
  decision; spoof it to bypass an IP restriction or gain privilege. (PortSwigger PRACTITIONER
  "manipulating the handshake" lab.)
- Session handling: the WS messages run in the session of the handshake; a flaw there (e.g. the session
  is fixed at handshake and not re-validated) is exploitable over the long-lived connection.
- Custom headers: app-specific handshake headers are attack surface; fuzz/modify them.
Clone/edit the handshake in Burp Repeater, then send messages over the new connection.

## Why both matter
Message tampering reaches the classic injection sinks; handshake tampering reaches the trust/session
decisions made once per connection. Map the message format AND the handshake before deciding which to
attack. For the cross-site case (opening the handshake from another origin), see `cswsh.md`.
