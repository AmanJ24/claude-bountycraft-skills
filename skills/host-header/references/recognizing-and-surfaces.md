# Recognizing Host header attacks and their surfaces

## The one-line model
`Host` (and override headers like `X-Forwarded-Host`) is attacker-controllable, but apps trust it
to (a) name their own domain for absolute URLs, (b) route the request to a back-end, or (c) make an
auth/cache decision. Any of those three trusts, without validation, is the bug.

## Why it arises
- Off-the-shelf apps/frameworks don't know their deployed domain, so they read it from the Host:
  `<a href="https://$_SERVER['HTTP_HOST']/support">`, redirect `Location` built from Host, reset
  emails, `<script src>` imports.
- Reverse proxies / load balancers / CDNs route on the Host; if that routing is unvalidated it can
  be misdirected.
- Many stacks honor `X-Forwarded-Host` (and similar) BY DEFAULT without the owner knowing - the
  Host can look locked while the override is wide open.

## Surfaces to hunt, by sink
| Sink | Signal | Exploit |
|---|---|---|
| Password reset / email link | reset link domain mirrors the request Host | reset poisoning -> ATO |
| Reflected Host in body/redirect/script-src | marker host appears unencoded in the response | via a cache -> stored XSS / redirect for all users |
| Reverse proxy routing on Host | arbitrary Host still reaches app; Collaborator DNS hit | routing-based SSRF into internal net |
| "Internal only" / admin gated on host | `/admin` 403 publicly | `Host: localhost`/intranet -> auth bypass |
| Host used in a query/command | SQL error / timing on Host payload | classic injection via Host |
| Virtual hosts on shared server | internal name resolves to private IP | vhost brute-force to internal site |

## Recon checklist
- Does an arbitrary Host still return the app (default vhost)? Does "Invalid Host header" appear (then
  try overrides/ambiguity)?
- Supply a marker domain you control (exploit server / Collaborator) and trace where it surfaces.
- Grep responses for your Host value: body, `Location`, `Set-Cookie` domain, `<base>`, `<script src>`.
- Note the front end (CDN/proxy) from headers (`Via`, `X-Cache`, `Server`): routing + cache surface.
