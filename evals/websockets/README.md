# WebSockets skill - eval results

Target: PortSwigger WebSockets labs (authorized, rode the user's live account session). Date: 2026-12-24.
Drivers: browser page JS (open a WebSocket, send messages) and a RAW PYTHON socket (ssl + manual
handshake + masked frames) for handshake-header control.

## Result: 2/3 GREEN; CSWSH is Collaborator + victim-bot gated

| Lab | Tier | Technique | Result |
|---|---|---|---|
| Manipulating WebSocket messages to exploit vulnerabilities | APPRENTICE | send raw XSS message over the WS (bypass client-side encoding) | GREEN |
| Manipulating the WebSocket handshake to exploit vulnerabilities | PRACTITIONER | X-Forwarded-For spoof in the handshake + WAF-bypass XSS, via a raw Python WS client | GREEN |
| Cross-site WebSocket hijacking | PRACTITIONER | exploit-server page opens the wss cross-site, exfil chat history | NOT DRIVEN: needs Burp Collaborator (OOB) + victim bot |

## GREEN labs - details

- **Manipulate messages (XSS via WS)**: the chat input encodes `<`/`>` client-side, but I opened a raw
  `new WebSocket('wss://LAB/chat')` from the page console and sent
  `{"message":"<img src=1 onerror='alert(document.domain)'>"}`. The server broadcast it; the chat page
  rendered it and the XSS fired; lab is-solved.
- **Manipulate the handshake (X-Forwarded-For)**: the live chat has a WAF that rejects XSS and bans the
  sender's IP. Browsers cannot set `X-Forwarded-For` on a WS handshake, so I wrote a raw Python WebSocket
  client (TLS socket + manual `GET /chat` Upgrade handshake with a custom `X-Forwarded-For` header + a
  masked text frame). Findings:
  - A plain `<img ... onerror='alert(1)'>` -> `{"error":"Attack detected: Event handler"}` (and IP ban).
  - Spoofing a fresh `X-Forwarded-For` per connection gave a FRESH WAF evaluation each time (bypassing the
    IP ban) - this is the handshake-manipulation technique the lab teaches.
  - The WAF blocks the `on*=` "Event handler" pattern and the literal `alert`. Bypass:
    `<img src=x onerror = prompt(1)>` - spaces around `=` beat the `onerror=` regex, and `prompt` avoids
    the `alert` filter. The server ACCEPTED and broadcast it (`{"user":"You","content":"<img src=x
    onerror = prompt(1)>"}`); lab is-solved. (XSS-filter-bypass detail cross-ref `xss`.)

## CSWSH (not driven)

The CSWSH lab requires hosting an attacker page on the exploit server that opens the wss cross-site, sends
the `READY` init command, and exfiltrates the victim's chat history to a **Burp Collaborator** URL (OOB),
then DELIVER_TO_VICTIM (the victim bot). Both Burp Collaborator and the victim bot are unavailable this
session (the victim bot was down all run; no Collaborator without Burp). The CSWSH MECHANISM is
understood and documented (`references/cswsh.md`): the `/chat` handshake is cookie-only with no Origin
check, and `READY` returns the chat history, so a cross-origin page inherits the victim's session two-way.
Only the OOB exfil + victim delivery are gated - not a skill defect.

## Skill gaps surfaced
None. Message injection, the X-Forwarded-For handshake spoof + IP-ban bypass, the WAF-keyword obfuscation,
and the CSWSH design all matched the skill's references. The raw-Python-WebSocket approach is a reusable
way to control WS handshake headers where the browser cannot (and where wscat/websocket-client are not
installed).
