# HTTP Request Smuggling - extracted notes tag index

## Sub-variant -> notes
- CL.TE: 01, 02, 04, 05, 07
- TE.CL: 01, 02, 04, 05, 07
- TE.TE (TE-header obfuscation): 01, 04
- CL.0: 03, 06
- H2.0 / HTTP/2-downgrade smuggling (H2.CL, H2.TE): 01, 03, 04, 06
- HTTP/2 CRLF / header injection splitting on downgrade: 04
- connection-state / connection-locked CL.TE: 03
- client-side desync (CSD, victim-browser poisoning): 03
- pause-based desync (server-side + MITM): 03
- request tunnelling: 01 (prevention note), 04
- Expect: 100-continue trick: 04

## Detection -> notes
- timing-based detection (make back-end block waiting for bytes): 02, 04
- confirm with harmless prefix + follow-up on one connection (404/reflected): 02, 06
- single-connection "send group in sequence" (Burp): 04, 06
- pipelining-vs-real-smuggling disambiguation (clean/dirty probes): 04
- attack-surface recon (proxy/CDN headers Via/X-Cache/X-Forwarded/cloud; connection reuse): 07

## Impact -> notes
- bypass front-end security controls (reach /admin): 05, 07
- reveal front-end request rewriting (leak injected headers): 05
- bypass client-cert (X-SSL-CLIENT-CN) auth: 05
- capture other users' requests (session cookie theft / mass ATO): 02, 05
- reflected XSS without interaction: 05
- on-site -> open redirect -> malicious JS: 05
- web cache poisoning (persistent): 02, 05
- web cache deception (steal victim data from cache): 02, 05
- client-side: reach single-server / unreachable sites via victim browser: 03

## Real-world / tooling
- REAL: 02 (Kettle PayPal + CDN chaining), 03 (amazon H2.0, CSD case studies), 07 (bounty-oriented).
- tooling: Burp Repeater (Update-Content-Length off; send group in sequence single connection), HTTP Request Smuggler extension, Turbo Intruder, single-packet primitive.

## EVAL (Burp-gated)
All PortSwigger request-smuggling labs need raw malformed HTTP/1 (conflicting CL/TE, exact byte counts) sent over a single reused connection, or HTTP/2-downgrade / single-packet primitives. Browser fetch/XHR and curl cannot craft/control these the way the labs require; Burp (Repeater single-connection / Turbo Intruder / HTTP Request Smuggler) is required. Burp not running this session -> eval PENDING-BURP (documented tooling wall, not a skill defect). CL.0 detection is the most curl-approachable (keep-alive + pipelined follow-up) but still fiddly; the classic CL/TE labs are not curl-driveable.

## PortSwigger lab ladder (eval, Burp-gated)
- PRACTITIONER: basic CL.TE; basic TE.CL; obfuscating the TE header; bypass front-end controls (CL.TE/TE.CL); reveal front-end rewriting; capture other users' requests; deliver reflected XSS; CL.0.
- EXPERT: web cache poisoning; web cache deception; advanced HTTP/2 + client-side desync labs.
