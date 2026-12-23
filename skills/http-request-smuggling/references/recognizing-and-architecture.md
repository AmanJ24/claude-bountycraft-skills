# Recognizing a smuggling-prone architecture

## The precondition: a server chain with connection reuse
Classic request smuggling needs TWO chained HTTP servers that can disagree about request boundaries, and
a back-end connection that is REUSED for multiple requests (so leftover bytes attach to the next request).
user -> front-end (CDN / load balancer / reverse proxy) -> back-end(s). Without a front-end, classic
smuggling does not apply - but client-side desync (see the CL.0/HTTP2 reference) can still hit
single-server sites.

## Detecting the front-end / proxy (from responses)
Look for headers and behaviors that reveal a proxy/CDN in front:
- `Via`, `X-Cache` / `X-Cache-Hits`, `Age`, `X-Served-By`, `X-Timer` (Fastly), `X-Amz-Cf-Id` /
  `X-Amz-Cf-Pop` (CloudFront), `Server: cloudflare` + `CF-RAY`, Akamai (`X-Akamai-*`), Varnish
  (`X-Varnish`), `X-Forwarded-For` / `X-Forwarded-Host` / `X-Forwarded-Proto` being honored.
- Cloud hosting, a WAF, or an edge that enforces auth/rate-limits while the origin seems to trust
  forwarded requests.
- Different error pages / server banners for different paths (front-end vs back-end handling).

## Does the back-end reuse connections?
Keep-alive is the default in HTTP/1.1. Connection reuse is required for the smuggled prefix to reach the
next request. Some desyncs are "connection-locked" (only visible on a reused connection) - always test on
a single reused connection, not just fresh connections.

## HTTP version matters
- Classic CL.TE/TE.CL/TE.TE need HTTP/1 at the point of disagreement.
- HTTP/2 end-to-end is IMMUNE (one unambiguous length mechanism) - do not chase CL/TE there.
- An HTTP/2 front-end over an HTTP/1 back-end (HTTP DOWNGRADING) is a prime target: the downgrade
  reintroduces ambiguity and enables H2.CL/H2.TE and CRLF/header-injection smuggling. In Burp, switch
  Repeater to HTTP/1 for classic tests, keep HTTP/2 to test downgrade.

## Quick surface checklist (from the bounty-oriented source)
- Reverse proxy / LB / CDN present? (headers above)
- Multiple requests over one connection (keep-alive)?
- Inconsistent request handling across the chain?
- Both Content-Length and Transfer-Encoding honored somewhere?
- Endpoints not expecting a body (static files, server-level redirects, non-POST handlers)? -> CL.0
  candidates.
- A front-end that enforces controls the back-end trusts? -> control-bypass target.
- Caching anywhere? -> cache poisoning/deception target.
High-value endpoints: login/auth, admin, anything behind a CDN/WAF.

## Mental model
A desync is a disagreement about request LENGTH between front-end and back-end. Everything downstream (the
impact) comes from your leftover bytes being prepended to the next request on the connection. Find the
disagreement first; impact second.
