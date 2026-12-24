# Extraction: PayloadPlayground - Web Cache Deception guide (modern)

- Vuln type / sub-variant: WCD as the inverse of cache poisoning, via four discrepancy classes: path confusion (appended segments), delimiter discrepancies, static-extension mapping, static-directory traversal. Plus a safe confirmation method.
- Target type: CDN-fronted apps (Cloudflare/Akamai/Fastly/CloudFront) with per-user authenticated pages.
- Recon signal: cache rules keyed on extension/prefix/Cache-Control while the origin normalizes/ignores suffixes.
- Root cause: caching rules (syntactic: extension, prefix, Cache-Control) vs routing rules (origin normalization that ignores trailing segments/collapses slashes/strips suffixes). WCD = a URL the cache sees as static but the origin routes to a dynamic authenticated handler.
- Exploitation steps:
  - T1 path confusion: /account/settings/nonexistent.css -> origin /account/settings, cache caches .css; also /account;foo.css, /account%2f%2e%2e%2fx.css, /account/..%2fsettings.css.
  - T2 delimiters: /api/account?;%0aignored.css; Tomcat `;` matrix params route /api/account;x.css to /api/account while the cache key keeps ...x.css. Fuzz ; %3f %23 %0a %0d %00 \ (%5c), raw + encoded.
  - T3 static-extension/dir: /profile.css (origin->/profile), /profile.js?x=1, /static/..%2f..%2faccount. Test a wide extension list.
  - T4 safe confirmation (2 accounts): Account A requests the WCD URL once (private page?); then re-request with NO cookies (fresh client) - if you get A's data, it's cacheable. Use ?wcd=<random> cache-buster while mapping; only drop it for the final controlled proof.
- Bypasses used: extension/delimiter/traversal; cache-buster hygiene.
- Impact: unauthenticated attacker reads another user's private response (PII, password-reset tokens, API keys, anti-CSRF tokens -> CSRF bypass).
- Bounty: n/a (reference).
- One-line lesson: hunt the SEAM between cache and origin; build a small fuzz list of extensions + delimiters, automate the authenticated-then-anonymous request pair, and watch cache-status headers; confirm with two accounts you control, never a real user.
- High-value targets: account/profile/billing, CSRF-token pages, API-key/settings pages, password-reset confirmations, /api/me /api/account JSON. Pairs with request-smuggling (same discrepancies) and is the twin of web cache poisoning.
- Prevention: cache by content type + Cache-Control:public; authenticated responses no-store/private; normalize both layers or reject ambiguity; strict-match routes (disable Spring suffix matching, Tomcat matrix params, Express catch-alls); never cache Set-Cookie; Cloudflare Cache Rules on content type + bypass on auth cookies.
- Source: PayloadPlayground, Web Cache Deception guide. https://payloadplayground.com/blog/web-cache-deception-guide
