# Extraction: PortSwigger Academy - HTTP request smuggling (topic)

- Vuln type / sub-variant: The classic smuggling spine: CL.TE, TE.CL, TE.TE (TE-header obfuscation), plus HTTP/2 downgrade context and browser-powered smuggling pointer.
- Target type: Any app with a chain of HTTP servers (user -> front-end/reverse-proxy/load-balancer -> back-end) that reuse back-end connections. Primarily HTTP/1; HTTP/2-front-end-over-HTTP/1-back-end via downgrade.
- Recon signal: front-end + back-end present (proxy headers, cloud); back-end connection reuse; the app accepts both Content-Length and Transfer-Encoding.
- Root cause: HTTP/1 has two ways to delimit a request (Content-Length and Transfer-Encoding: chunked). Spec says ignore CL if both present, but chained servers disagree: some don't support request TE, or can be induced to ignore an obfuscated TE. Front-end and back-end then disagree on request boundaries, so part of the attacker's request is prepended to the next request on that connection.
- Exploitation steps:
  - CL.TE: front-end uses CL, back-end uses TE. Send CL:13 + TE:chunked, body `0\r\n\r\nSMUGGLED`; back-end's 0-chunk terminates, SMUGGLED starts the next request.
  - TE.CL: front-end uses TE, back-end uses CL. CL:3 + TE:chunked, body `8\r\nSMUGGLED\r\n0\r\n\r\n`; back-end (CL:3) stops after "8", SMUGGLED is the next request. (Burp: uncheck Update-Content-Length, include trailing \r\n\r\n.)
  - TE.TE: both support TE but one ignores an OBFUSCATED TE header; then behaves as CL.TE or TE.CL. Obfuscations: `Transfer-Encoding: xchunked`, `Transfer-Encoding : chunked` (space before colon), duplicate TE, tab before value, leading space, `X: X[\n]Transfer-Encoding: chunked`, newline before the colon.
- Bypasses used: TE-header obfuscation variants; HTTP/2 downgrade introduces more.
- Impact: bypass security controls, access sensitive data, compromise other users (critical).
- Bounty: n/a (reference).
- One-line lesson: find two chained servers that disagree about where a request ends (CL vs TE, or obfuscated TE), craft one ambiguous request, and prepend attacker bytes onto the next victim's request.
- Prevention: HTTP/2 end-to-end, disable downgrading; front-end normalize + back-end reject ambiguous and close TCP; never assume no body; discard connection on exceptions.
- Source: PortSwigger Web Security Academy, HTTP request smuggling (topic). https://portswigger.net/web-security/request-smuggling
