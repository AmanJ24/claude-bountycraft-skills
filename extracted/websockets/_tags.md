# WebSockets - extracted notes tag index

## Sub-variant -> notes
- manipulate message contents -> XSS/SQLi/XXE/cmd: 01, 03, 04
- manipulate the handshake (X-Forwarded-For trust, session, custom headers): 01
- CSWSH (CSRF on handshake, cookie-only, no Origin/token; two-way): 01, 02, 03, 04, 05, 06
- Origin validation flaws (allowlist vs denylist/substring; Gorilla CheckOrigin=true): 03, 04
- exfil via READY / server-sent history: 02, 06
- tunneled protocols over WS (MQTT/STOMP/AMQP); Socket.IO handshake: 04
- SSPP via Socket.IO (cross-ref prototype-pollution): 04
- WS race conditions (WS Turbo Intruder); Ping-of-Death DoS; connection exhaustion: 04, 03
- replay (nonce/timestamp); message-level authz; service tunneling (VNC/FTP/SSH): 03
- transport (wss://), permessage-deflate CRIME/BREACH: 03

## Real-world / CVE
- REAL CSWSH: 05 Coda/Grammarly $800 (missing Origin check); Gitpod 2023 (GHSA-f53g-frr2-jhpf, ATO): 03; Spring STOMP RCE CVE-2018-1270: 03. Lab map: 06.

## Channel / driveability (eval)
- manipulate-messages (XSS via WS): driveable (open WS, send payload): 01
- manipulate-handshake (spoof X-Forwarded-For): driveable (crafted handshake): 01
- CSWSH: needs Burp Collaborator (OOB exfil) + exploit-server victim bot: 02, 06

## PortSwigger lab ladder (eval)
- APPRENTICE: Manipulating WebSocket messages to exploit vulnerabilities
- PRACTITIONER: Manipulating the WebSocket handshake to exploit vulnerabilities; Cross-site WebSocket hijacking
