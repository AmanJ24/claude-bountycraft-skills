# HTTP Request Smuggling - source candidates and scrape resolution

Queue 2, Tier 1, skill 5/5 (LAST). Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).
NOTE: eval is Burp-gated (needs Burp Repeater single-connection / Turbo Intruder / HTTP/2 downgrade / the
single-packet primitive); Burp is NOT running this session, so this skill ships research-complete with the
eval marked PENDING-BURP.

## Scraped (7 source files, covering 15-20+ distinct techniques)
- 01 PortSwigger Academy request-smuggling topic (CL.TE / TE.CL / TE.TE, HTTP/2 downgrade, prevention) - https://portswigger.net/web-security/request-smuggling
- 02 PortSwigger Research "HTTP Desync Attacks: Request Smuggling Reborn" (Kettle 2019, foundational) - https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn
- 03 PortSwigger Research "Browser-Powered Desync Attacks" (Kettle 2022: CL.0, client-side desync, pause-based) - https://portswigger.net/research/browser-powered-desync-attacks
- 04 HackTricks HTTP Request Smuggling / Desync (full catalogue incl. HTTP/2, obfuscations, tooling) - https://hacktricks.wiki/en/pentesting-web/http-request-smuggling/index.html
- 05 PortSwigger Academy exploiting (impacts: bypass controls, reveal rewriting, capture requests, XSS, open redirect, cache poison/deception) - https://portswigger.net/web-security/request-smuggling/exploiting
- 06 PortSwigger Academy CL.0 request smuggling - https://portswigger.net/web-security/request-smuggling/browser/cl-0
- 07 Jayesh Kunwal REAL "From Basics to Bounty" writeup (detection + real-world chaining) - https://medium.com/@jayeshkunwal/http-request-smuggling-from-basics-to-bounty-4a799f2e18c2

## Distinct techniques covered across the 7
CL.TE, TE.CL, TE.TE (TE-header obfuscations: xchunked, space-before-colon, dup headers, tab, leading space, X:X[\n]TE, newline-before-colon), CL.0, H2.0, HTTP/2 request smuggling + HTTP/2 downgrade (H2.CL, H2.TE, CRLF/header-injection in h2), client-side desync (CSD) + browser-powered desync + pause-based desync, request tunnelling, response queue poisoning, detection (timing technique for CL.TE/TE.CL; differential-response probe), impacts (bypass front-end controls, reveal front-end rewriting, bypass client-cert auth, capture other users' requests incl. session tokens, reflected-XSS-without-interaction, on-site->open redirect, web cache poisoning, web cache deception), tooling (HTTP Request Smuggler extension, Turbo Intruder, single-packet attack / "send group in sequence single connection"). Real: Kettle's disclosed desync findings; jayeshkunwal bounty chaining.

## Not used (coverage saturated)
- YouTube videos, scribd slide dumps, PortSwigger PDFs of the same slides, hacktricks zh mirror; PS sub-pages finding/advanced/http2/client-side-desync/request-tunnelling are summarized within 01/03/04/05 (can backfill if a gap surfaces).

## Paywalled / skipped
- None used were paywalled (jayeshkunwal readable). No hard paywall encountered.

## EVAL NOTE (Burp-gated)
All PortSwigger request-smuggling labs require crafting raw malformed HTTP/1 requests (conflicting CL/TE, exact byte counts, no auto Content-Length) and sending request groups over a single reused connection, or the single-packet/HTTP/2-downgrade primitives. These need Burp Repeater (Update-Content-Length off, "send group in sequence (single connection)"), Turbo Intruder, or the HTTP Request Smuggler extension. A browser's fetch/XHR cannot send the required malformed requests or control connection reuse, and curl cannot easily hold the ambiguous CL/TE framing + pipelined follow-up on one socket the way the labs need. Burp is not running this session (burp MCP ECONNREFUSED), so the eval is PENDING-BURP. This is a documented tooling wall (the pilot queue already flagged Request Smuggling as Burp-gated), NOT a skill defect.
