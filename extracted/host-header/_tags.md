# Host header - technique tags across sources

- host-header-injection: 01,02,04,05
- override-headers (X-Forwarded-Host, X-Host, X-Forwarded-Server, X-HTTP-Host-Override, Forwarded): 02,03,04,05
- ambiguous-requests (dup Host, absolute-URL request line, line-wrapping/indent, port injection): 02
- flawed-validation-bypass (suffix/subdomain match, SNI check, non-numeric port): 02
- password-reset-poisoning (basic / via middleware XFH / dangling markup): 02,03,04,05
- web-cache-poisoning-via-host (integrated cache, cache-key preservation): 02,04,05,06
- classic-server-side-via-host (SQLi): 02
- auth-bypass / restricted-functionality (Host: localhost/intranet -> /admin): 02
- vhost-brute-forcing (internal sites same server, private IP): 02
- routing-based-ssrf (misroute via proxy to internal net; Collaborator DNS confirm; 192.168/10.x; malformed request line @-trick): 02
- connection-state-attack (validate only first request on reused connection): 02
- hop-by-hop / Connection-header abuse (strip XFF, cache-key): 06
- mitigations (relative URLs, configured canonical domain, allowlist/ALLOWED_HOSTS, disable override headers, proxy allowlist): 01,04,05,06
