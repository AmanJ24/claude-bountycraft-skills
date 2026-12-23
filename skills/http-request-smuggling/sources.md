# HTTP Request Smuggling - sources

7 sources covering 15-20+ distinct techniques. Each has a structured note in
`extracted/http-request-smuggling/`. Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no
paywall bypass).

## References / methodology
1. PortSwigger Web Security Academy, HTTP request smuggling (topic; CL.TE/TE.CL/TE.TE, prevention). https://portswigger.net/web-security/request-smuggling - note 01
5. PortSwigger Web Security Academy, Exploiting HTTP request smuggling (impacts). https://portswigger.net/web-security/request-smuggling/exploiting - note 05
6. PortSwigger Web Security Academy, CL.0 request smuggling. https://portswigger.net/web-security/request-smuggling/browser/cl-0 - note 06
4. HackTricks, HTTP Request Smuggling / HTTP Desync Attack (full catalogue, timing detection, HTTP/2 CRLF, pipelining-vs-smuggling). https://hacktricks.wiki/en/pentesting-web/http-request-smuggling/index.html - note 04

## Foundational research (James Kettle / PortSwigger Research)
2. HTTP Desync Attacks: Request Smuggling Reborn (2019) - the reliable Detect/Confirm/Explore/Exploit methodology + timing detection; real PayPal/CDN findings. https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn - note 02
3. Browser-Powered Desync Attacks (2022) - CL.0, H2.0, connection-state, client-side desync, pause-based desync; amazon H2.0. https://portswigger.net/research/browser-powered-desync-attacks - note 03

## Real-world / practical
7. Jayesh Kunwal, HTTP Request Smuggling: From Basics to Bounty (attack-surface recon + real-world chaining). https://medium.com/@jayeshkunwal/http-request-smuggling-from-basics-to-bounty-4a799f2e18c2 - note 07

## Tools / further references cited within the sources
- Burp Repeater (Update-Content-Length off; "send group in sequence (single connection)"; HTTP/1 vs HTTP/2 toggle), HTTP Request Smuggler Burp extension, Turbo Intruder, the single-packet attack primitive.
- PortSwigger Research "HTTP/2: The Sequel Is Always Worse" (HTTP/2 smuggling) and the Academy sub-pages finding / advanced / http2-downgrading / client-side-desync / request-tunnelling (summarized within 01/03/04/05; backfill if a gap surfaces).

## Not used (coverage saturated / video / slide dumps)
- YouTube videos, scribd slide PDFs, PortSwigger PDF copies of the same slides, hacktricks zh mirror.

## Paywalled / skipped
- None used were paywalled (jayeshkunwal readable). No hard paywall encountered this run.
