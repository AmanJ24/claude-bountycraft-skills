---
name: host-header
description: >-
  Find and exploit HTTP Host header attacks: password reset poisoning,
  web cache poisoning via the Host, routing-based SSRF, authentication
  bypass, virtual-host brute-forcing, classic injection via Host, and
  connection-state attacks. Covers override headers (X-Forwarded-Host),
  ambiguous-request and flawed-validation bypasses, and hop-by-hop abuse.
  Use when a target reads its own domain from the request, sits behind a
  reverse proxy/CDN, emails reset links, or routes on the Host.
---

# HTTP Host header attacks

## Core idea
The `Host` header is user-controllable input (any proxy tool can set it), yet apps
routinely trust it to name their own domain or to route a request. If the app reflects
it, builds absolute URLs from it, routes on it, or makes an auth/cache decision from it
without validation, you can inject a payload. When `Host` itself is locked down, the same
trust usually leaks through override headers (`X-Forwarded-Host` and friends) or through
ambiguous requests that different components parse differently. First documented by James
Kettle (2013), expanded in "Cracking the lens".

## 1. Recognize it
Trigger points where a Host-derived value becomes dangerous:
- **Password-reset / email links** built from the Host -> reset poisoning (account takeover).
- **Reflected Host** in the response body, a `Location` redirect, or a `<script src>`/`<link>`
  import. Reflected XSS via Host is usually NOT directly exploitable (you can't make a victim
  send a bad Host), but a **web cache** turns it into stored XSS for all users.
- **Reverse proxy / load balancer / CDN** that routes on the Host -> routing-based SSRF.
- **"Internal users only" functionality** gated on the Host (e.g. `Host: localhost`) -> auth bypass.
- **Host value flowing into a query / command** -> classic SQLi/injection via Host.
- Off-the-shelf apps/frameworks that don't know their own domain (`$_SERVER['HTTP_HOST']`).

## 2. Where it hides
Password-reset and "forgot password" flows; redirect/`Location` responses; absolute URLs in
emails and HTML; CDN/reverse-proxy front ends; admin panels restricted by host/IP; virtual
hosts sharing a server with internal sites; anything that respects `X-Forwarded-Host` by default.

## 3. Test methodology
1. **Baseline**: can you change `Host` and still reach the app? Use a tool that keeps the Host
   separate from the target IP (Burp does; see `references/detection-and-bypasses.md`). If an
   arbitrary Host still works, you are on the default vhost: study what the app does with it.
2. **Probe the sink**: supply a marker host (your exploit-server / Collaborator domain) and watch
   where it lands: in a reset email, a redirect, a cached response, or a DNS lookup from the server.
3. If `Host` is validated / "Invalid Host header": switch to **override headers**
   (`X-Forwarded-Host`, `X-Host`, `X-Forwarded-Server`, `X-HTTP-Host-Override`, `Forwarded`;
   Param Miner "Guess headers") or **ambiguous requests** (duplicate Host, absolute-URL request
   line, space-indented Host, `Host: site.com:payload`). Full ladder in
   `references/detection-and-bypasses.md`.
4. **Match the sink to an exploit** (details in the per-sink references):
   - reset poisoning -> `references/password-reset-poisoning.md`
   - web cache poisoning via Host -> `references/web-cache-and-classic-sinks.md` (and cross-ref the
     `web-cache-poisoning` skill)
   - routing-based SSRF, malformed request line, connection-state -> `references/routing-ssrf-and-connection-state.md`
   - auth bypass / vhost brute-force / SQLi via Host -> `references/web-cache-and-classic-sinks.md`
5. Confirm impact on an authorized target only.

## 4. Known bypass / evasion patterns (summary)
- **Override headers** when Host is validated: `X-Forwarded-Host: evil` with a legit `Host`.
- **Duplicate Host** (front-end honors first, back-end last) and **absolute-URL request line**
  (`GET https://site/ HTTP/1.1` + a payload Host) exploit component discrepancies.
- **Line-wrapping** (leading space before a second Host) bypasses dup-Host blocks.
- **Port injection** `Host: site.com:payload` when the validator strips the port.
- **Suffix / subdomain matching** flaws: `Host: notsite.com` or `Host: evil.site.com`.
- **Connection-state**: send an innocent first request, then the malicious one on the SAME
  connection, when only the first is validated.
- **Malformed request line** `GET @internal/path HTTP/1.1` -> `http://backend@internal/path`.
- **Hop-by-hop** (`Connection: X-Forwarded-For`) to strip a routing/auth header across a proxy chain.
Full lists: `references/detection-and-bypasses.md`.

## 5. Common false positives
- Reflected Host XSS with **no cache** in front: not exploitable (you can't force a victim's Host).
- An arbitrary Host accepted because the target is simply the server's **default vhost** (interesting,
  but only exploitable if a sink actually trusts the value).
- A reset email that uses a Host-derived link but the token is **single-use and already consumed**,
  or the link domain is actually built from a configured value, not the Host.
- A Collaborator DNS hit from Host that is just the **front-end's own resolver**, not a routable SSRF.
- `X-Forwarded-Host` reflected but the app only uses it for logging.

## 6. Reporting
Show the request (the exact `Host`/`X-Forwarded-Host`/ambiguous construction), the sink reacting
(poisoned reset link with a valid token, cached response served to a second request, internal-only
page returned, a DNS/HTTP hit from an internal component, SQL error), and the concrete impact:
account takeover, SSRF into the internal network, mass stored XSS via cache, or auth bypass. State
you used only your own accounts / the lab victim and an authorized scope. Severity in impact terms,
not "Host header is reflected". Prevention in `references/reporting-and-prevention.md`.

## 7. Sources
See `sources.md` (PortSwigger topic + exploiting + password-reset; James Kettle's 2013 foundational
post; Vaadata; HackTricks hop-by-hop / Nathan Davison). Cross-ref skills: `web-cache-poisoning`,
`web-cache-deception`, `ssrf`, `http-request-smuggling`, `cors`.
