# Extraction: PortSwigger Academy - Web cache deception (topic)

- Vuln type / sub-variant: WCD via cache/origin discrepancies: static-extension rule abuse (path-mapping + delimiter + delimiter-decoding discrepancies) and static-directory rule abuse (normalization discrepancies, origin-side and cache-side). Based on Black Hat USA 2024 research.
- Target type: apps behind a shared cache/CDN (Cloudflare/Akamai/Fastly/CloudFront) that cache by static extension or directory while the origin routes differently.
- Recon signal: a cache in front (cache-status headers); cache rules that store `.css/.js/...` or `/static/`/`/assets/` unconditionally; authenticated pages (account/API-key) that the origin serves for odd URLs.
- Root cause: the cache KEY and the origin's ROUTING disagree. The cache stores a response it thinks is a static asset; the origin resolved the same URL to a dynamic authenticated handler. The bug is the disagreement, not either server alone.
- Exploitation steps (per lab):
  1. Path mapping (APPRENTICE): origin ignores a trailing segment, so /my-account/wcd.js maps to /my-account; the cache stores it as .js. Lure the victim to it, then read the cached page.
  2. Delimiter discrepancies (PRACTITIONER): origin treats a char (`;` etc.) as a delimiter and strips the rest; cache keeps the full path with the .js suffix. /my-account;wcd.js -> origin /my-account, cache caches .js. Test all ASCII delimiters + extensions (.css/.ico/.exe) with Burp Intruder (turn OFF payload encoding); use the PortSwigger WCD delimiter list.
  3. Delimiter-decoding discrepancies: origin decodes an encoded delimiter before parsing (so %3b acts as `;`) while the cache does not.
  4. Static-directory + normalization (PRACTITIONER x2): cache caches everything under /static/ or /assets/; use a traversal so the origin normalizes back to a dynamic route. Two variants: origin normalizes the traversal (cache doesn't) and cache normalizes (origin doesn't). Detect normalization on each side separately.
- Methodology: use a CACHE BUSTER (unique query/path value) while testing so you don't pollute the live cache; DETECT cached responses via cache-status headers (X-Cache: hit/miss, cf-cache-status, Age). Confirm the private page is served to an unauthenticated requester.
- Bypasses used: extension append, delimiters (raw + encoded), traversal/normalization.
- Impact: read another user's authenticated page from the cache -> API keys, session tokens, CSRF tokens, PII; auth bypass; privesc.
- Bounty: n/a (reference). Lab ladder: path-mapping (APPRENTICE); path-delimiters, origin-normalization, cache-normalization (PRACTITIONER).
- One-line lesson: find a URL the CACHE classifies as a cacheable static asset but the ORIGIN routes to an authenticated dynamic page; the four discrepancy classes are path-mapping, delimiters, delimiter-decoding, and normalization.
- Prevention: cache by content type + explicit Cache-Control, not by extension/directory; normalize paths identically on both layers or reject ambiguity; never cache authenticated responses / Set-Cookie.
- Source: PortSwigger Web Security Academy, Web cache deception (topic). https://portswigger.net/web-security/web-cache-deception
