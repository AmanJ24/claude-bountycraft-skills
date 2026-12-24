# Extraction: PortSwigger - Testing for WebSockets security vulnerabilities (topic)

- Vuln type / sub-variant: The WS attack spine: manipulate MESSAGE contents (input vulns), manipulate the HANDSHAKE (design flaws), and cross-site WebSocket hijacking (CSWSH).
- Target type: apps using WebSockets (chat, live updates, trading, collaboration) over an HTTP-initiated long-lived bidirectional connection.
- Recon signal: Burp Proxy WebSockets history shows WS traffic; the handshake is a GET with Upgrade: websocket + Sec-WebSocket-Key + Cookie.
- Root cause: WS carries user actions and sensitive data; virtually any HTTP vuln can arise over WS, and data flows in BOTH directions (server->client messages can carry attacker data to other users).
- Exploitation steps:
  - Manipulate messages (Burp Proxy intercept / Repeater): tamper the JSON, e.g. chat {"message":"Hello"} rendered as <td>Hello</td> -> send {"message":"<img src=1 onerror='alert(1)'>"} for XSS against the recipient. (APPRENTICE lab.) Same channel reaches SQLi/XXE/cmd injection; blind vulns may need OAST.
  - Manipulate the handshake (Burp Repeater: attach/clone/reconnect, edit the handshake): abuse trust in headers (X-Forwarded-For), session handling (the WS session = the handshake's session), custom headers. (PRACTITIONER lab: spoof X-Forwarded-For to bypass an IP restriction / escalate.)
  - CSWSH: cross-domain WS connection from an attacker page handled in the victim's session (CSRF on the handshake); two-way. (See CSWSH note.)
- Bypasses used: message tampering; handshake header spoofing.
- Impact: XSS/SQLi/XXE/cmd via messages; privilege/IP bypass via handshake; CSWSH -> actions + data theft.
- Bounty: n/a (reference). Lab ladder: manipulate-messages (APPRENTICE), manipulate-handshake (PRACTITIONER), CSWSH (PRACTITIONER).
- One-line lesson: treat a WS as untrusted input in BOTH directions; tamper message contents for classic injection, tamper the handshake for header/session trust flaws, and check the handshake for CSRF (CSWSH).
- Prevention: wss://; hard-code the endpoint URL; CSRF-protect the handshake; treat received data as untrusted both ways.
- Source: PortSwigger Web Security Academy, Testing for WebSockets security vulnerabilities. https://portswigger.net/web-security/websockets
