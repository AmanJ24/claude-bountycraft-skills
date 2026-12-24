# Abusing Hop-by-Hop Headers | HackTricks (summary of Nathan Davison's research)

Source URL: https://hacktricks.wiki/en/pentesting-web/abusing-hop-by-hop-headers.html
(summarizes https://nathandavison.com/blog/abusing-http-hop-by-hop-request-headers)
Scraped: 2026-12-24

---

Hop-by-hop fields apply to a single transport connection and must NOT be forwarded by a proxy. In HTTP/1.1, the `Connection` header names additional fields the recipient must consume and remove before forwarding. RFC 9110 hop-by-hop fields: Connection, Keep-Alive, Proxy-Authenticate, Proxy-Authorization, TE, Trailer, Transfer-Encoding, Upgrade. HTTP/2 and HTTP/3 prohibit connection-specific fields (except `TE: trailers`).

## Abuse
Problems arise when front-end and back-end disagree about which fields were removed, or which component owns a control. `Connection: X-Forwarded-For` can make one proxy strip an auth-relevant field before a later component sees it.

## Testing hop-by-hop handling (authorized chain only)
Use an endpoint that echoes request headers, or inspect origin logs. Compare the same HTTP/1.1 request three ways: no probe field; a harmless probe field; and that field named in `Connection`:
  curl --http1.1 -i http://127.0.0.1:8080/echo
  curl --http1.1 -i -H 'X-HBH-Probe: marker' http://127.0.0.1:8080/echo
  curl --http1.1 -i -H 'X-HBH-Probe: marker' -H 'Connection: close, X-HBH-Probe' http://127.0.0.1:8080/echo
If the third looks like the first at the origin, some hop removed the field (does not prove the client's Connection list survived the first proxy). Header-injection order and the upstream HTTP version matter; a response-code difference alone is not a bypass.

## Stripping a header added by the same proxy
A second proxy is not always needed: if a reverse proxy applies the client's `Connection` list AFTER a request-header rewrite hook, the client can nominate a field the proxy just added (demonstrated with `rewriteRequestHeaders` in @fastify/reply-from). Do NOT supply the marker in the client request; the test is whether the nomination removes a PROXY-added value.
  curl --http1.1 -i -H 'Connection: X-Proxy-Marker' http://127.0.0.1:8080/echo

## Bypassing controls with X-Forwarded-For
Nominate `X-Forwarded-For` as hop-by-hop. In a multi-proxy chain an earlier proxy may attach the real client IP yet pass the client's `Connection` list; a later proxy strips the IP field. The origin then sees a proxy address or no provenance field. A spoofed XFF value is not required. This is an authorization issue only if downstream code trusts the proxy address or fails open when the field is missing.

## Cache interaction
If a nominated field changes the origin response but is absent from the cache key, a shared cache may store the altered response for later requests with the same key (response must be cacheable). `Connection: Cookie` requests removal of Cookie before forwarding; by itself it does not make a cache store a cookie-tailored response. A cache-poisoning claim still needs a response-changing input omitted from the cache key and a cacheable response.

## Related CVEs/advisories
Fabio header manipulation (GHSA-q7p4-7xjv-j3wf); Pingora forwards client-nominated Connection to HTTP/1 upstreams (GHSA-vx4q-2c55-cvmg); @fastify/reply-from (GHSA-gwhp-pf74-vj37). Cross-ref request smuggling (Connection used to drop framing headers) and web cache poisoning.

## Lesson
Headers that select a back-end, carry a client IP, or gate auth can be stripped/forwarded inconsistently across a proxy chain via `Connection`; test both sides of each hop, and never trust XFF / Host-adjacent routing headers without validation.
