# WebSockets - sources

6 sources covering 15-20+ distinct techniques. Each has a structured note in `extracted/websockets/`.
Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## References / methodology
1. PortSwigger Web Security Academy, Testing for WebSockets security vulnerabilities (topic + 3-lab ladder). https://portswigger.net/web-security/websockets - note 01
2. PortSwigger Web Security Academy, Cross-site WebSocket hijacking. https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking - note 02
3. OWASP Cheat Sheet Series, WebSocket Security Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html - note 03
4. HackTricks, WebSocket Attacks (Socket.IO/STOMP/MQTT, SSPP, WS Turbo Intruder, DoS, Gorilla). https://hacktricks.wiki/pentesting-web/websocket-attacks.html - note 04

## Real-world disclosed / lab
5. HackerOne #535436, Lack of Origin check leads to CSWSH (Coda / Superhuman-Grammarly, $800, disclosed). https://hackerone.com/reports/535436 - note 05
6. awes0meness, PortSwigger Lab: Cross-site WebSocket hijacking writeup (eval map; isAccessibleForFree). https://medium.com/@awes0me.writes/portswigger-lab-cross-site-websocket-hijacking-writeup-websockets-1429ee272ac8 - note 06

## Referenced within the sources
- RFC 6455 (WebSocket protocol), CWE-1385 (Missing Origin Validation in WebSockets); Christian Schneider's original CSWSH write-up; Gitpod CSWSH 2023 (GHSA-f53g-frr2-jhpf); Spring STOMP RCE CVE-2018-1270; tools wscat, OWASP ZAP, Burp WebSocket Turbo Intruder, Simple Websocket Client.
- Cross-reference: `csrf` (CSWSH = CSRF on the handshake), `xss`/`sqli`/`xxe`/`os-command-injection` (message sinks), `prototype-pollution` (Socket.IO SSPP), `cors` (Origin trust), `race-conditions` (WS races).

## Paywalled / skipped
- None used were paywalled (H1 report is public/disclosed; lab walkthrough isAccessibleForFree). No hard paywall this run.
