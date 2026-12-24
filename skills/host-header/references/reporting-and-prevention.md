# Reporting and prevention

## Reporting a Host header finding
Lead with impact, not "the Host header is reflected". Include:
- The exact request: the `Host` / `X-Forwarded-Host` / duplicate-Host / absolute-URL / line-wrapped
  construction you used, and how you bypassed any validation.
- The sink reacting: a poisoned reset link carrying a VALID token; a cached response with your payload
  served to a second (clean) request; an internal-only page returned; a DNS/HTTP callback from an
  internal component; a SQL error/timing from a Host payload.
- Concrete impact: account takeover (reset poisoning), SSRF into the internal network (and what you
  reached), mass stored XSS via cache, authentication bypass, or data access.
- Scope note: you used only your own accounts / the lab victim and stayed within authorized scope; for
  routing-based SSRF, note you did NOT pivot further into internal infrastructure without authorization.

### Severity framing
- Reset poisoning / auth bypass: High/Critical (ATO, access-control break).
- Routing-based SSRF: Critical (internal network reach, often RCE-adjacent).
- Cache poisoning via Host: High (persistent, affects all users).
- Reflected-only with no cache and no sink: informational.

## Prevention (what to recommend)
- **Don't use the Host in server-side code.** Prefer RELATIVE URLs; this alone kills most cache
  poisoning.
- **Absolute URLs**: take the domain from a server-side CONFIG value, not the Host. This eliminates
  reset poisoning.
- **Validate the Host** against an allowlist of permitted domains; reject/redirect unknown hosts
  (e.g. Django `ALLOWED_HOSTS`). Validate the port too; normalize before use.
- **Don't support override headers** you don't need, especially `X-Forwarded-Host` (and `X-Host`,
  `X-Forwarded-Server`, `X-HTTP-Host-Override`, `Forwarded`); remember they may be ON by default.
- **Proxy/LB**: forward only to an allowlist of back-end domains; never route on an unvalidated Host;
  don't host internal-only apps on the same server as public content.
- **Connection handling**: validate the Host on EVERY request, not just the first on a connection;
  don't assume all requests on a reused connection share the first one's Host.
- **Hop-by-hop**: normalize/strip `Connection`-nominated fields consistently across every hop; don't
  let clients strip proxy-added auth/routing headers.
