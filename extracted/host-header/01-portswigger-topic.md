# Note: HTTP Host header attacks (PortSwigger topic)

- **Vuln type / sub-variant**: Host header injection (umbrella) - the app trusts the user-controllable Host (or an override header) in server-side logic.
- **Target type**: Any app that reads the domain from the Host header to build absolute URLs (reset emails, script imports), route requests (reverse proxy / load balancer / CDN), or make auth/cache decisions.
- **Recon signal**: Off-the-shelf apps that don't know their own domain; absolute URLs in emails/responses; a reverse proxy / CDN front end; `<a href="https://$_SERVER['HOST']/...">`.
- **Root cause**: Flawed assumption that Host is not user-controllable -> implicit trust, no validation/escaping. Host can also be overridden by default-on headers (X-Forwarded-Host) the owner didn't scrutinize. Often insecure CONFIG, not code.
- **Exploitation**: Depends on the sink - password-reset poisoning, web cache poisoning, routing-based SSRF, classic SSVuln (SQLi), auth bypass, vhost brute-force, connection-state.
- **Bypasses**: X-Forwarded-Host and friends; ambiguous requests (dup Host, absolute URL, line-wrapping); port injection; subdomain/suffix matching flaws.
- **Impact**: Account takeover, SSRF into internal network, cache poisoning (mass XSS), auth bypass.
- **Lesson**: Treat Host (and X-Forwarded-Host) as untrusted input; use relative URLs or a configured domain; validate against an allowlist; don't support override headers.
- **Source**: HTTP Host header attacks, PortSwigger Web Security Academy, https://portswigger.net/web-security/host-header, 2026-12-24.
