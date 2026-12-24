# WCD reporting and prevention

## Reporting
Lead with the discrepancy class and the concrete secret exposed:
1. Class: path-mapping / delimiter (which char) / delimiter-decoding / normalization (which side).
2. Evidence: the crafted URL; the origin's authenticated 200 (with the secret) for that URL; the
   cache-status headers proving storage (`X-Cache: hit`, `Age`, `cf-cache-status: HIT`); and the
   unauthenticated read of the secret - in a lab, the victim's (carlos's) data via the exploit-server
   deliver; in your own testing, YOUR data via a fresh no-cookie client, noting a real victim is
   deliverable via the exploit server.
3. Discipline note: you used a unique cache-buster while mapping and two of your own accounts, and never
   cached a real user's live data.
4. Impact: cross-user exposure of API key / session token / CSRF token / PII; auth bypass (cached
   authenticated content served to the unauthenticated); privilege escalation; CSRF-defense bypass. Rate
   it as cross-user data exposure / ATO, not "cache misconfiguration".

## Prevention (fix BOTH layers; one-layer fixes drift back open)
- Cache by CONTENT TYPE + explicit `Cache-Control: public`, never by URL extension or directory. An
  HTML `Content-Type: text/html` response must never be cached because the path ends in `.css`.
- Authenticated responses send `Cache-Control: no-store, private` and the cache MUST honor it (do not let
  the CDN override origin cache directives for "static-looking" paths).
- Normalize paths and delimiters IDENTICALLY on cache and origin, or reject ambiguity: make the origin
  return 404/redirect for unexpected suffixes/delimiters instead of silently routing them to a dynamic
  handler.
- Strict-match dynamic routes: disable Spring suffix matching, Tomcat matrix parameters (or make them not
  alter routing), Express wildcard catch-alls that resolve `/account/anything` to the account handler.
- Never cache a response that sets a cookie (`Set-Cookie` = per-user).
- Vary the cache key by `Authorization` for authenticated requests.
- Cloudflare and similar: enable Cache Deception Armor, and use Cache Rules that match on response content
  type and bypass the cache for authenticated cookies, rather than the legacy "cache everything by
  extension" rule.

## Verify after fixing
Re-run the two-account test: the unauthenticated request to the WCD URL should return a login redirect or
a non-private response with `cf-cache-status: BYPASS` / no hit - never the authenticated body.
