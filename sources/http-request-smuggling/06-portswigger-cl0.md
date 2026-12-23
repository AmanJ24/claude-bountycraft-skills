# CL.0 request smuggling | PortSwigger

Source URL: https://portswigger.net/web-security/request-smuggling/browser/cl-0
Scraped: 2026-12-24

---

Based on Kettle's Browser-Powered Desync Attacks. Many smuggling attacks don't need CL/TE conflict at all.

## CL.0 concept
Some servers can be persuaded to IGNORE the Content-Length header, assuming each request ends at the end of the headers (effectively Content-Length: 0). If the BACK-END does this but the FRONT-END still uses Content-Length to find the request end, you get a desync: CL.0. Crucially, the request uses a perfectly normal, accurate Content-Length header (browser-compatible, no CL/TE tampering).

## Testing for CL.0
Send a request whose body contains a partial request, then a normal follow-up, on the same connection; check whether the follow-up's response was affected by the smuggled prefix:
  POST /vulnerable-endpoint HTTP/1.1
  Host:... / Connection: keep-alive / Content-Type: application/x-www-form-urlencoded / Content-Length: 34
  \r\n
  GET /hopefully404 HTTP/1.1
  Foo: x   (then a normal GET / follow-up)
If the follow-up gets a 404, the back-end treated the body (GET /hopefully404) as the start of a new request. In Burp Repeater: two tabs (setup + follow-up) in a group, "Send group in sequence (single connection)", Connection: keep-alive.

In the wild: mostly on endpoints NOT expecting POST (they assume no body) - server-level redirects and static-file endpoints are prime candidates.

## Eliciting CL.0
If no endpoint is vulnerable outright: trigger a header-based server error that makes the server respond without consuming the body off the socket (and not close the connection) - an alternative CL.0 vector. Or use a GET with an OBFUSCATED Content-Length hidden from the back-end but not the front-end (same header-obfuscation idea as TE.TE).

## Exploiting
Same server-side attacks as classic smuggling (bypass controls, capture requests, poison cache, etc.). Lab: CL.0 request smuggling (PRACTITIONER).

## H2.0
Sites that downgrade HTTP/2 to HTTP/1 can have an equivalent "H2.0" issue if the back-end ignores the downgraded request's Content-Length.

## Prevention
Never assume a request has no body (root cause of CL.0 and client-side desync); see the general request-smuggling prevention measures. Leads into client-side desync attacks (victim's browser poisons its own connection).
