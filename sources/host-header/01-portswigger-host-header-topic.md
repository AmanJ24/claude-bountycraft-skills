# HTTP Host header attacks | PortSwigger (topic)

Source URL: https://portswigger.net/web-security/host-header
Scraped: 2026-12-24

---

Misconfigurations and flawed logic expose sites to attacks via the HTTP Host header. Attack types (lab ladder): password reset poisoning, web cache poisoning via the Host header, exploiting classic server-side vulns (SQLi) via Host, bypassing authentication / accessing restricted functionality, virtual-host brute-forcing, routing-based SSRF, connection-state attacks.

## The Host header
Mandatory in HTTP/1.1; specifies the domain the client wants (GET /x HTTP/1.1\nHost: site.com). It routes requests to the right back-end when multiple sites share an IP: virtual hosting (one server, many sites) or routing via an intermediary (load balancer / reverse proxy / CDN; all domains resolve to the intermediary's IP, which uses Host to pick the back-end). Analogy: an apartment building's single street address + the recipient's name (Host).

## What is a Host header attack
Sites that handle the Host value unsafely (implicit trust, no validation/escaping) let an attacker inject payloads that manipulate server-side behavior ("Host header injection"). Off-the-shelf apps often don't know their own domain, so they read it from the Host header to build absolute URLs (e.g. a password-reset link in an email): <a href="https://_SERVER['HOST']/support">. Since Host is user-controllable (Burp Proxy), this enables web cache poisoning, business-logic flaws, routing-based SSRF, and classic server-side vulns (SQLi).

## How they arise
The flawed assumption that the Host header is not user-controllable -> implicit trust + inadequate validation. Even if Host is handled securely, it can be OVERRIDDEN via other headers (X-Forwarded-Host and friends) that are often supported by default and not scrutinized. Many of these are insecure CONFIGURATION (integrating third-party components without understanding the options), not insecure code.

## Prevention
- Avoid using the Host header in server-side code; prefer relative URLs (stops web cache poisoning).
- Protect absolute URLs: specify the current domain in config, reference that, not the Host header (stops password-reset poisoning).
- Validate the Host against an allowlist (e.g. Django ALLOWED_HOSTS); reject/redirect unrecognized hosts.
- Don't support Host-override headers (especially X-Forwarded-Host); they may be on by default.
- Allowlist permitted domains at the load balancer / reverse proxy (stops routing-based SSRF).
- Don't host internal-only apps on the same server as public content (vhost manipulation).
