---
name: websockets
description: Use when a web app uses WebSockets (a wss:// or ws:// connection opened via an HTTP Upgrade handshake, carrying JSON or other messages for chat, live updates, trading, collaboration, or Socket.IO), and you want to attack it. Covers manipulating message contents to reach classic injection over the socket (XSS delivered to other users, SQL injection, XXE, OS command injection, and blind vulnerabilities needing OAST), manipulating the WebSocket handshake to abuse header trust (X-Forwarded-For), session handling, and custom headers, and cross-site WebSocket hijacking (CSWSH) which is a CSRF vulnerability on the handshake where the connection is authenticated only by an auto-sent cookie with no CSRF token and no Origin validation, giving the attacker two-way read and write in the victim's session (exfiltrating chat history or sensitive server messages, or performing actions as the victim). Also covers Origin-validation flaws (allowlist vs denylist, Gorilla CheckOrigin returning true), WebSockets tunneling messaging protocols (MQTT, STOMP, AMQP) and Socket.IO (including server-side prototype pollution), WebSocket race conditions and denial of service, and the wss/SameSite/CSRF-token/message-authz defenses. Cross-references csrf, xss, sqli, prototype-pollution and the sibling sinks. Research/methodology only: it does not send requests to live targets.
---

# WebSockets

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's WebSockets topic and
cross-site WebSocket hijacking page; the OWASP WebSocket Security cheat sheet; HackTricks' WebSocket
attacks catalogue; a real disclosed HackerOne CSWSH report against Coda/Grammarly; and a PortSwigger CSWSH
lab walkthrough). Every pattern traces to `sources.md`.

**The one idea:** a WebSocket is a long-lived, bidirectional channel opened by an HTTP Upgrade handshake.
Two facts make it exploitable: (1) messages flow BOTH ways and are usually trusted, so whatever a normal
HTTP parameter could carry (XSS, SQLi, XXE, command injection) a WebSocket message can carry too, and
server->client messages can deliver attacker data to OTHER users; and (2) the handshake is just an HTTP
request the browser sends with the victim's cookies, and WebSockets are NOT bound by the Same-Origin
Policy, so if the handshake is authenticated only by a cookie with no CSRF token and no Origin check, any
site can open the socket in the victim's session.

Three attack shapes:
- **Manipulate messages** -> classic injection over the socket (and XSS to other users).
- **Manipulate the handshake** -> abuse trusted headers (X-Forwarded-For), session binding, custom headers.
- **Cross-site WebSocket hijacking (CSWSH)** -> CSRF on the handshake giving two-way access in the
  victim's session.

**Exploit = tamper message contents to reach a sink, tamper the handshake to abuse header/session trust,
or hijack the handshake cross-site (CSWSH) to act as and read data from the victim.**

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. CSWSH and
message injection hit real users' sessions and data, so test only on a sanctioned lab (PortSwigger) or an
authorized target, keep OAST payloads non-destructive and in scope, and never hijack a real user's
session outside an authorized test. See `../../CLAUDE.md`.

**Scope boundary:** WebSockets is the delivery channel; the payoffs belong to sibling skills. The XSS a
message delivers is `xss`; a message argument reaching a DB/shell/parser is `sqli` / `os-command-
injection` / `xxe`; CSWSH is the WebSocket case of `csrf` (its handshake is CSRF-able); a Socket.IO merge
that pollutes a prototype is `prototype-pollution`; an Origin-trust flaw overlaps `cors`. Here the socket
is how the payload or the hijack is delivered.

## 1. Recognize it

- **A WebSocket connection**: `wss://`/`ws://` opened via a `GET ... Upgrade: websocket` handshake with
  `Sec-WebSocket-Key` and a `Cookie`. Burp Proxy shows a WebSockets history tab; DevTools Network shows a
  "101 Switching Protocols" + a WS frames view. Socket.IO shows `EIO=`/`transport=websocket`.
- **What it carries**: chat, live notifications, collaborative-doc edits, trading/data feeds - often JSON
  messages that render in other users' browsers or trigger server actions.
- **The decisive handshake question (CSWSH)**: is the handshake authenticated ONLY by a cookie, with no
  CSRF token / unpredictable value, and is the `Origin` header unvalidated? If so it is CSWSH-able.
- **Tells**: a message rendered into HTML for another user (XSS); a message that triggers a privileged
  action; a handshake trusting `X-Forwarded-For`; an `init`/`READY`-style command that makes the server
  return history/sensitive data.

## 2. Where it hides

Chat/live-support widgets, collaborative editors (docs/whiteboards), trading and dashboard feeds,
notification channels, and Socket.IO/STOMP/MQTT-over-WS apps. CSWSH is most impactful where the socket
returns sensitive data on connect (chat history, account data) or performs sensitive actions from client
messages. Message injection is most impactful where a message is relayed to OTHER users and rendered
(stored XSS over WS) or reaches a backend sink.

## 3. Test methodology

1. **Find and open the socket.** Locate the handshake and message format (Burp WS history / DevTools /
   wscat). Note the init command and what the server returns.
2. **Tamper messages.** Send injection payloads in message fields: XSS (`<img src=1 onerror=...>` in a
   chat message rendered to another user), SQLi/XXE/command-injection in server-processed fields; use
   OAST for blind. (APPRENTICE message lab.)
3. **Tamper the handshake.** Clone/edit the handshake (Burp Repeater) to spoof `X-Forwarded-For`, change
   session/custom headers, or reach extra attack surface. (PRACTITIONER handshake lab.)
4. **Test CSWSH.** Check the handshake for a CSRF token and Origin validation. Open the `wss://` URL from
   a DIFFERENT origin (a page you control / a WS client extension); if it connects in the victim's
   session and returns data, it is CSWSH-able. Build an attacker page: `new WebSocket(wss)`, send the
   init command (`READY`), and exfiltrate every `onmessage` to your server. Deliver to the victim.
5. **Framework/transport.** For Socket.IO, test the handshake/events and server-side prototype pollution;
   for STOMP/MQTT/AMQP-over-WS, inject into the tunneled protocol; try WS race conditions (WS Turbo
   Intruder) and DoS (oversized/malformed frames) carefully.
6. **Prove impact**: XSS firing for another user, the sink reached, or (CSWSH) the victim's data
   exfiltrated / an action performed as them - on an authorized target only.

## 4. Known techniques (summary)

**Message + handshake:** injection via message contents (XSS/SQLi/XXE/cmd, OAST for blind); handshake
abuse (X-Forwarded-For trust, session binding, custom headers). Detail in
`references/message-and-handshake-attacks.md`.

**CSWSH:** CSRF on a cookie-only, token-less handshake with no Origin check; two-way read+write; exfil the
init-command response (chat history); Origin-validation flaws (allowlist vs denylist/substring, Gorilla
`CheckOrigin` returning true, cross-origin+subdomain cookie). Detail in `references/cswsh.md`.

**Frameworks / tunneling / DoS:** Socket.IO (handshake, events, server-side prototype pollution),
MQTT/STOMP/AMQP over WS, WS race conditions (WS Turbo Intruder), DoS (Ping-of-Death malformed frame,
connection exhaustion, flooding), service tunneling. Detail in `references/frameworks-tunneling-dos.md`.

**Impact:** stored/reflected XSS to other users, SQLi/XXE/RCE via sinks, account takeover via CSWSH (data
theft + actions as the victim), SSPP->RCE via Socket.IO, DoS. Real: Coda/Grammarly CSWSH ($800), Gitpod
CSWSH (account takeover), Spring STOMP RCE.

## 5. Common false positives

- **Reflected message XSS that is sanitized.** The server/recipient escapes your payload; confirm it
  actually executes (ideally for another user).
- **Handshake has a CSRF token / validates Origin.** Then CSWSH does not apply; a connection you open
  cross-site is rejected or has no token - not a finding.
- **CSWSH with nothing sensitive over the socket.** You hijacked the connection but it neither returns
  sensitive data nor performs sensitive actions; show real impact (data exfil or an action).
- **Sec-WebSocket-Key mistaken for auth.** It is an anti-caching random value, not a CSRF token; its
  presence does not protect the handshake.
- **Same-origin "CSWSH".** Opening the socket from the SAME origin proves nothing; CSWSH requires a
  cross-origin page and the victim's cookie being sent.
- **DoS/race claimed without control.** A dropped connection or a timing blip is not a finding; show a
  reproducible, bounded effect on an authorized target.

## 6. Reporting

Lead with the shape (message injection / handshake abuse / CSWSH) and the impact. For message injection,
show the exact message and the sink firing (XSS for another user, SQL/OAST evidence). For handshake abuse,
show the tampered handshake and the resulting privilege/access. For CSWSH, show the cookie-only, token-
less, Origin-unvalidated handshake, the attacker page opening the socket cross-site in the victim's
session, and the two-way impact (the exfiltrated chat history/credentials, or the action performed as the
victim); note you tested only with your own accounts / the lab victim and never hijacked a real user.
State severity as account takeover / cross-user XSS / data theft / RCE, not "WebSocket quirk". Give the
fix: `wss://`; hard-code the endpoint URL; protect the handshake with a CSRF token AND validate `Origin`
against an allowlist (not denylist/substring); `SameSite` cookies; treat messages as untrusted in both
directions (validate/encode -> no XSS/SQLi/XXE); per-action authorization; size/rate limits and
backpressure for DoS; keep WS libraries patched. Detail in `references/methodology-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (6 sources, 6 extracted notes) with links.
