# Routing-based SSRF, malformed request line, and connection-state attacks

## Routing-based SSRF ("Host header SSRF")
Intermediary components (in-house load balancers, reverse proxies) receive public requests and forward
them to a back-end. If they route on an UNVALIDATED Host, you can make them forward your request to an
arbitrary system. These intermediaries sit in a privileged position (public-facing AND on the internal
network), so this can turn a load balancer into a gateway to the whole internal net.

Steps:
1. Put your Collaborator domain in the `Host`; a DNS/HTTP hit from the target (or an in-path system)
   confirms you can route to arbitrary domains.
2. Find internal IPs: leaked addresses, company hostnames that resolve to private IPs, or brute-force
   standard private ranges (`192.168.0.0/16`, `10.0.0.0/8`).
3. Set `Host` to an internal IP/host to reach an internal-only service (e.g. an admin panel) and act
   (the lab routes to the internal admin and deletes user `carlos`). The internal response often comes
   back IN-BAND, so this is drivable without OOB once you know the internal host.

## SSRF via a malformed request line
Custom proxies that build the upstream URL by prefixing the request-line path with `http://backend`
can be abused when the path starts with `@`:
```
GET @private-intranet/example HTTP/1.1
```
-> upstream `http://backend-server@private-intranet/example`, which most HTTP libs read as host
`private-intranet` with username `backend-server`. (PortSwigger "SSRF via flawed request parsing" lab.)

## Connection-state attacks
Many servers reuse a connection for multiple request/response cycles and wrongly assume properties like
`Host` are identical for every HTTP/1.1 request on that connection. If validation (or routing) is done
only on the FIRST request:
- Send an innocent first request with a valid Host, then the malicious request with your payload Host
  on the SAME connection. The back-end applies the first request's validation/routing context to the
  second. (PortSwigger "Host validation bypass via connection state attack".)
- Drive it with Burp Repeater's "send group in sequence (single connection)", or a raw keep-alive
  socket sending two requests back-to-back without closing.

This vector amplifies routing-based SSRF, reset poisoning, and cache poisoning, because the reverse
proxy may route BOTH requests to the host from the first one.

## Driving notes
Routing-based SSRF detection often wants Collaborator, but the actual internal-access exploit (and the
connection-state and malformed-request-line labs) return the result in-band, so they are drivable with
curl / a raw socket once the internal target is known.
