# Extraction: PortSwigger Academy - CL.0 request smuggling

- Vuln type / sub-variant: CL.0 (and H2.0) - desync with a normal, accurate Content-Length, no CL/TE conflict.
- Target type: servers (often the back-end) that ignore Content-Length on endpoints not expecting a body - static files, server-level redirects, error paths.
- Recon signal: endpoints that aren't expecting POST; server-level redirects; static-file handlers.
- Root cause: the back-end treats Content-Length as 0 (request ends at the headers) while the front-end honors CL to find the request end.
- Exploitation steps:
  - Probe: on one keep-alive connection, send POST /endpoint with Content-Length matching a body that contains a partial request (`GET /hopefully404 HTTP/1.1\r\nFoo: x`), then a normal follow-up `GET /`. If the follow-up returns 404 (or is otherwise affected), the back-end parsed the body as a new request -> CL.0 confirmed. No header tampering.
  - Burp: two tabs (setup + follow-up) in a group, "Send group in sequence (single connection)", Connection: keep-alive.
  - Elicit CL.0 if no endpoint is vulnerable: trigger a header-based server error that responds without consuming the body (and doesn't close the connection); or use GET with an obfuscated Content-Length hidden from the back-end but not the front-end.
  - H2.0: same idea where an HTTP/2 request is downgraded and the back-end ignores its Content-Length.
  - Exploit: same server-side attacks as classic smuggling.
- Bypasses used: endpoint selection (non-POST handlers); obfuscated CL; error-eliciting.
- Impact: full server-side smuggling via browser-compatible requests; precursor to client-side desync.
- Bounty: n/a (reference; part of Browser-Powered Desync).
- One-line lesson: a perfectly normal request desyncs when the back-end ignores the body - probe static/redirect/non-POST endpoints with a partial-request body + follow-up on one connection and watch for a 404 on the follow-up.
- Prevention: never assume a request has no body.
- Source: PortSwigger Web Security Academy, CL.0 request smuggling. https://portswigger.net/web-security/request-smuggling/browser/cl-0
