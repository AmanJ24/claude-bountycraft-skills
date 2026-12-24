# Note: Abusing hop-by-hop headers (HackTricks / Nathan Davison)

- **Vuln type / sub-variant**: Connection-header abuse adjacent to Host attacks - stripping/forwarding routing + auth headers (X-Forwarded-For) across a proxy chain; cache-key interaction.
- **Target type**: Multi-proxy / reverse-proxy chains (load balancers, CDNs) that honor the HTTP/1.1 `Connection` header's nomination list.
- **Recon signal**: Behavior changes when a header is named in `Connection:`; echo endpoints / origin logs show a field removed at a later hop; XFF-based IP trust.
- **Root cause**: Front-end and back-end disagree on which hop-by-hop fields to remove; `Connection: X-Forwarded-For` can strip an auth-relevant field before the component that trusts it.
- **Exploitation (authorized chain only)**:
  - Test: send a request without a probe field, with a harmless probe field, and with that field named in `Connection`; compare at the origin.
  - Strip a proxy-added header (`Connection: X-Proxy-Marker`) when the proxy applies the client's Connection list after a rewrite hook (@fastify/reply-from).
  - Nominate `X-Forwarded-For` as hop-by-hop to drop the real client IP -> bypass IP-based auth if downstream fails open/trusts the peer.
  - Cache: a nominated field that changes a cacheable response but is absent from the cache key can poison the shared cache.
- **Bypasses**: Connection nomination; ordering + HTTP version differences across hops.
- **Impact**: IP-based auth bypass, header-based access control bypass, cache poisoning; related to request smuggling (dropping framing headers).
- **CVEs**: Fabio GHSA-q7p4-7xjv-j3wf; Cloudflare Pingora GHSA-vx4q-2c55-cvmg; @fastify/reply-from GHSA-gwhp-pf74-vj37.
- **Lesson**: Headers that route, carry client IP, or gate auth can be inconsistently stripped/forwarded via `Connection`; validate and normalize at every hop.
- **Source**: HackTricks, Abusing Hop-by-Hop Headers (summarizing nathandavison.com), https://hacktricks.wiki/en/pentesting-web/abusing-hop-by-hop-headers.html, read 2026-12-24.
