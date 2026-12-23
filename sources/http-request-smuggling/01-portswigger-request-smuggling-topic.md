# HTTP request smuggling | PortSwigger Web Security Academy

Source URL: https://portswigger.net/web-security/request-smuggling
Scraped: 2026-12-24

---

HTTP request smuggling interferes with how a website processes sequences of HTTP requests from one or more users. Often critical: bypass security controls, access sensitive data, compromise other users. Primarily HTTP/1; HTTP/2 sites can be vulnerable depending on back-end architecture. First documented 2005, repopularized by PortSwigger research (HTTP Desync Attacks 2019; HTTP/2 The Sequel Is Always Worse; Browser-Powered Desync Attacks).

## What happens
Modern apps chain HTTP servers: user -> front-end (load balancer / reverse proxy) -> back-end(s). The front-end forwards multiple requests over one back-end connection; the receiving server must determine where one request ends and the next begins. If front-end and back-end disagree about request boundaries, an attacker sends an ambiguous request interpreted differently by each, so part of the attacker's request is prepended to the NEXT request, interfering with its processing.

## Root cause
HTTP/1 gives two ways to specify where a request ends: Content-Length (CL, byte length) and Transfer-Encoding: chunked (TE, chunks ending with a 0-size chunk). The spec says if both are present, ignore CL, but this only resolves ambiguity for a single server, not a chain. Problems: some servers don't support TE in requests; some can be induced not to process TE if it is obfuscated. If front-end and back-end treat the (possibly obfuscated) TE header differently, they disagree on boundaries -> smuggling.

Note: HTTP/2 end-to-end is immune (single robust length mechanism). But many sites speak HTTP/2 at the front-end over HTTP/1 back-ends, requiring HTTP downgrading, which is fraught and enables additional attacks (see Advanced request smuggling / HTTP/2 downgrading).

## Classic attack shapes
Place both CL and TE in one HTTP/1 request and manipulate them so the two servers process differently:
- CL.TE: front-end uses Content-Length, back-end uses Transfer-Encoding.
  POST / HTTP/1.1 ... Content-Length: 13 / Transfer-Encoding: chunked \r\n\r\n 0 \r\n\r\n SMUGGLED
  Front-end reads 13 bytes (incl. SMUGGLED) and forwards; back-end sees chunked, the 0 chunk terminates, SMUGGLED is left as the start of the next request. (Basic CL.TE lab, PRACTITIONER.)
- TE.CL: front-end uses TE, back-end uses CL.
  Content-Length: 3 / Transfer-Encoding: chunked \r\n\r\n 8 \r\n SMUGGLED \r\n 0 \r\n\r\n
  Front-end (chunked) reads the 8-byte chunk then the 0 terminator; back-end (CL:3) reads 3 bytes (up to after "8"), leaving SMUGGLED as the next request. (Basic TE.CL lab.) In Burp Repeater uncheck "Update Content-Length" and include the trailing \r\n\r\n after the final 0.
- TE.TE: both support TE but one can be induced to ignore it by OBFUSCATING the header; then it behaves like CL.TE or TE.CL. Obfuscation examples: "Transfer-Encoding: xchunked", "Transfer-Encoding : chunked" (space before colon), duplicate TE headers, tab before value, leading space, "X: X[\n]Transfer-Encoding: chunked", a newline before the colon. (Obfuscating-TE-header lab.)

Note: these need HTTP/1 requests; browsers/Burp use HTTP/2 by default where advertised, so switch protocols in Burp Repeater (Inspector > Request attributes).

## Browser-powered request smuggling
The same attacks can be done with fully browser-compatible requests that desync using a normal Content-Length header (CL.0 and client-side desync). This enables client-side variants where a victim's browser poisons its own connection, exposing even single-server sites and sites you can't reach directly. (See Browser-powered request smuggling.)

## Prevention
- Use HTTP/2 end to end; disable HTTP downgrading. If downgrading is unavoidable, validate the rewritten request against HTTP/1.1 (reject newlines in headers, colons in header names, spaces in the method).
- Front-end normalizes ambiguous requests; back-end rejects any still-ambiguous request and closes the TCP connection.
- Never assume requests won't have a body (root cause of CL.0 and client-side desync).
- Discard the connection on server-level exceptions.
- Enable upstream HTTP/2 for forward proxies. Disabling back-end connection reuse mitigates some attacks but not request tunnelling.

(Exploit impacts and finding methodology are in the Exploiting / Finding sub-pages: bypass front-end security controls, reveal front-end rewriting, capture other users' requests, response queue poisoning, web cache poisoning/deception, request tunnelling.)
