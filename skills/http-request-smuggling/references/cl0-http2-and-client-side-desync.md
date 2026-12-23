# CL.0, H2.0, HTTP/2 downgrade, and client-side / pause-based desync

Modern desyncs that do NOT need a CL/TE conflict (Kettle, Browser-Powered Desync Attacks). These use
browser-compatible requests and expand the attack to single-server sites and victims' browsers.

## CL.0 (back-end ignores the body)
Some servers ignore `Content-Length` and assume the request ends at the headers (length effectively 0) -
common on endpoints not expecting a body (static files, server-level redirects, error paths). If the
back-end does this but the front-end honors CL, you get a desync using a perfectly normal, accurate CL
header (no tampering).
Probe (one keep-alive connection):
```
POST /vulnerable-endpoint HTTP/1.1
Host: vulnerable-website.com
Connection: keep-alive
Content-Type: application/x-www-form-urlencoded
Content-Length: 34

GET /hopefully404 HTTP/1.1
Foo: x
```
then a normal follow-up `GET /`. If the follow-up returns 404 (the back-end parsed the body as a new
request), CL.0 is confirmed. Burp: two tabs (setup + follow-up) grouped, "send group in sequence (single
connection)", Connection: keep-alive. Prime targets: non-POST endpoints, static, redirects.
Eliciting CL.0 if nothing is vulnerable outright: trigger a header-based server error that responds
WITHOUT consuming the body (and does not close the connection); or send a GET with an OBFUSCATED
Content-Length hidden from the back-end but not the front-end.

## H2.0 and HTTP/2-downgrade smuggling
- H2.0: the HTTP/2-downgrade equivalent of CL.0 - the back-end ignores the downgraded request's
  Content-Length (demonstrated on amazon.com).
- HTTP/2 -> HTTP/1 downgrade (H2.CL / H2.TE): an HTTP/2 front-end rewrites to HTTP/1 for the back-end. If
  the front-end trusts the HTTP/2 `content-length` or a smuggled `transfer-encoding`, the rewritten HTTP/1
  request becomes ambiguous.
- CRLF / header injection in HTTP/2: HTTP/2 carries headers in a binary framing, so a header name/value
  containing CRLF or extra headers can, on downgrade, SPLIT into a smuggled second request (classic
  request splitting reborn). Inject into an HTTP/2 header/pseudo-header; look for a rewritten upstream
  header to confirm.
HTTP/2 end-to-end (no downgrade) is immune.

## Connection-state attacks
Some desyncs are "connection-locked": the first request on a connection is treated differently, or the
front-end makes a routing/validation decision once per connection. Detect connection-locked CL.TE by
sending the probe as the FIRST then a LATER request on the same connection and comparing.

## Client-side desync (CSD) - victim-browser poisoning
A request a BROWSER can send (a normal POST with a body) can desync the victim's OWN connection to the
site: the attacker's page makes the victim's browser send a request whose body is a smuggled prefix, so
the NEXT request the browser sends on that connection is prefixed by attacker content. No front-end
required - this hits single-server sites and lets you attack sites you cannot reach directly, entirely
through the victim's browser (0-click). Methodology: find an endpoint where the server reads a body it
shouldn't, build a fetch() that keeps the connection alive, then trigger the victim's follow-up. Impacts:
steal the victim's credentials/response, chain to stored XSS, etc.

## Pause-based desync
Exploit servers that begin processing before the full request arrives: PAUSE mid-request so the chain
splits the request at the pause point (timing-based). Server-side and MITM-powered variants.

## Why these matter
CL.0/H2.0 broaden smuggling to browser-compatible requests and non-chain targets; client-side desync
turns it into a client-side attack reaching victims and unreachable sites. "Never assume a request has no
body" is the root cause. All still need precise raw-request control (Burp / the HTTP Request Smuggler
extension) to craft and a single reused connection to confirm.
