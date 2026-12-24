# WebSockets - source candidates and scrape resolution

Queue 2, Tier 2, skill 2/4. Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).

## Scraped (6 source files, 15-20+ distinct techniques)
- 01 PortSwigger WebSockets topic (manipulate messages/handshake, 3-lab ladder) - https://portswigger.net/web-security/websockets
- 02 PortSwigger Cross-site WebSocket hijacking (CSWSH = CSRF on the handshake, two-way) - https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking
- 03 OWASP WebSocket Security Cheat Sheet (CSWSH, Origin validation, auth, input, DoS, Gitpod/Spring CVEs) - https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html
- 04 HackTricks WebSocket Attacks (full catalogue + tooling) - https://hacktricks.wiki/pentesting-web/websocket-attacks.html
- 05 HackerOne #535436 REAL CSWSH (Coda/Grammarly, missing Origin check, $800) - https://hackerone.com/reports/535436
- 06 awes0meness PortSwigger CSWSH lab walkthrough (eval map) - https://medium.com/@awes0me.writes/portswigger-lab-cross-site-websocket-hijacking-writeup-websockets-1429ee272ac8 (isAccessibleForFree)

## Distinct techniques
message tampering -> XSS/SQLi/cmd-injection/XXE over WS; blind vulns via WS needing OAST; handshake manipulation (trust X-Forwarded-For, session handling, custom headers); CSWSH (CSRF on handshake, cookie-only auth, no Origin check / no CSRF token; two-way read+write; exfil chat history via READY); Origin-header validation (allowlist, not denylist/substring; JS can't override Origin); SameSite + CSRF-token defenses; message-level authorization; replay (nonce/timestamp); DoS (connection exhaustion, message flooding, oversized, backpressure); permessage-deflate CRIME/BREACH; service tunneling (VNC/FTP/SSH + XSS); wss:// transport. Real: Coda/Grammarly CSWSH $800, Gitpod CSWSH 2023 (GHSA-f53g-frr2-jhpf, account takeover), Spring STOMP RCE CVE-2018-1270. Tools: wscat, OWASP ZAP, Burp WS features, Simple Websocket Client.

## Not used (coverage saturated)
- PortSwigger learning-path (= topic), YouTube, noise results.

## Paywalled / skipped
- None used were paywalled (H1 #535436 disclosed+public; lab walkthrough isAccessibleForFree). No hard paywall this run.

## EVAL NOTE
PortSwigger WS labs: (1) manipulate-messages (XSS via WS) - driveable by opening the WS and sending the payload; (2) manipulate-handshake (spoof X-Forwarded-For) - driveable via a crafted handshake; (3) CSWSH - needs Burp Collaborator (OOB exfil) + exploit-server deliver-to-victim (victim bot). Collaborator + victim bot unavailable this session.
