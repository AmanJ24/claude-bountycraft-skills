# Prevention and reporting

## What a strong report contains
- **The cache** (CDN/proxy/app-cache) and a hit/miss oracle proving caching.
- **The unkeyed input** (header/cookie) OR the **cache-key transformation** (excluded query/param/port,
  normalized encoding) that lets a payload ride without changing the key.
- **The harmful response** elicited (XSS / open redirect / resource-import hijack / broken redirect).
- **Proof it was cached and served to others**: the oracle showing a HIT, and the payload returned to a
  request that does NOT contain the malicious input (ideally from a clean browser on the plain URL).
- **Gadget + impact**: stored XSS to every visitor / CSRF-token theft / CPDoS, plus the affected URL's
  traffic and that it re-poisons indefinitely.
- Raw poison request, cached poisoned response, and the clean-request confirmation.

## Confirm before you claim (and clean up)
It is only a finding if it reproduces for a NORMAL browser on the REAL URL (not just your cache-buster
URL). The common false alarm is a KEYED-component difference (Param Miner buster, Accept-Encoding) that
makes it work only in Burp. After proving it, restore a clean cache entry; never leave a live cache
poisoned, and for keyless internal caches only ever poison with a domain you control.

## Fixes to recommend
- **Disable caching**, or cache ONLY truly-static responses (and be strict about "static" - an attacker
  must not be able to make the origin return a malicious "static" resource).
- **Don't take input from headers/cookies** for response generation; audit every page with Param Miner
  for unkeyed inputs and **strip or key** them (disable unneeded headers entirely).
- **Never exclude things from the cache key for performance - rewrite the request instead.** If you must
  key an input, use `Vary` or a custom cache key (and verify the CDN honors it).
- **Reject fat GET** (GET with a body) and method-override headers unless required.
- **Don't normalize the cache key** in ways that diverge from how the app parses the same input (port,
  encoding, delimiters); escape delimiters when concatenating keyed components.
- **Patch client-side gadgets even if they look unexploitable** - reflected XSS in a header/param, a
  resource file that reflects the query, an open redirect: a cache quirk can make any of them stored.
- Vet third-party/CDN defaults: many of these headers (`X-Forwarded-*`, `X-Original-URL`) are supported
  silently by frameworks/CDNs; disable what the site doesn't need.

## Cross-skill note
The payload WCP distributes is `xss` (or open-redirect/CSRF). `X-Forwarded-Host`/Host-header trust also
drives password-reset poisoning and routing bugs (`access-control`/host-header). Server-side fetch via
`X-Forwarded-Host` is `ssrf`. Web Cache DECEPTION (storing a victim's authenticated page) is a separate
class, only cross-referenced here.
