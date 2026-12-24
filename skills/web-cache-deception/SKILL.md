---
name: web-cache-deception
description: Use when a site sits behind a shared cache or CDN (Cloudflare, Akamai, Fastly, CloudFront, Varnish, visible from cache-status headers like X-Cache / cf-cache-status / Age) and serves per-user authenticated pages (account, billing, API-key, settings, /api/me), and you want to trick the cache into storing a victim's private response under a URL you control so you can read it unauthenticated. Covers the cache-key-vs-origin-routing discrepancy at its root, static-extension cache-rule abuse (appending .css/.js/.png to a dynamic route via path-mapping discrepancies where the origin ignores a trailing segment), delimiter discrepancies (a character such as ; ? # %23 %0a %0d %00 or backslash that the origin treats as a path terminator but the cache keeps literally, raw and percent-encoded), delimiter-decoding discrepancies, static-directory cache-rule abuse with normalization discrepancies (traversal like /static/..%2f..%2faccount resolved origin-side but not cache-side, and the reverse), cache-buster hygiene and cache-status detection, the safe two-account confirmation method, Cloudflare's cached-extension list and Cache Deception Armor plus its bypasses, and the escalation into arbitrary web cache deception and arbitrary cache poisoning (Cache-What-Where). Cross-references web-cache-poisoning (the twin) and http-request-smuggling (same URL-parsing discrepancies). Research/methodology only: it does not send requests to live targets.
---

# Web cache deception (WCD)

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's web-cache-deception
topic and its lab ladder; Omer Gil's foundational 2017 disclosure with the PayPal case; PayloadPlayground's
modern guide; Martin Doyhenard's "Gotta cache 'em all" DEF CON 32 research; PayloadsAllTheThings; and a
real PortSwigger path-delimiter lab walkthrough). Every pattern traces to `sources.md`.

**The one idea:** a shared cache in front of an app decides whether to STORE a response using fast,
syntactic rules (a static file extension, a `/static/` prefix, or `Cache-Control`), while the ORIGIN
decides what the URL MEANS using its own routing/normalization (which often ignores trailing segments,
treats some characters as delimiters, or resolves traversal). WCD is a URL crafted so the **cache
classifies it as a cacheable static asset while the origin resolves it to a dynamic, authenticated page**.
The origin returns the victim's private content; the cache sees a `.css` (or a `/static/` prefix) and
stores it under the attacker-chosen URL. The attacker then requests that URL with no cookies and reads the
victim's page out of the cache.

It is the mirror image of web cache poisoning: poisoning stores malicious content served to everyone;
deception stores a victim's private content for the attacker. Both live in the **gap between the cache key
and the origin's behavior**.

**Exploit = make one URL that the cache stores as static but the origin serves as the victim's
authenticated page -> the victim (lured to it) populates the cache -> you read their API key / session /
CSRF token / PII from the cache unauthenticated.**

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. WCD caches a
real user's private data in a shared cache, so test only on a sanctioned lab (PortSwigger) or an
authorized target, confirm with TWO accounts you control (never cache a real user's live data), use a
unique cache-buster while mapping so you do not pollute the production cache, and never leave a real
victim's response cached. See `../../CLAUDE.md`.

**Scope boundary:** WCD shares its root (cache-key vs origin discrepancy, delimiters, normalization) with
`web-cache-poisoning` (the twin, opposite direction) and `http-request-smuggling` (same URL-parsing
seams). The sensitive data it exposes (session token, CSRF token, API key, PII) feeds `access-control` /
`idor` / CSRF-bypass. Here the cache is the exfiltration channel; the discrepancy is the bug.

## 1. Recognize it

- **A shared cache / CDN** in front: cache-status headers in responses (`X-Cache: hit/miss`,
  `cf-cache-status`, `Age`, `X-Served-By`), vendor headers (Cloudflare `CF-RAY`, Fastly, Akamai, Varnish).
- **Cache rules keyed on syntax**: responses for `.css/.js/.png/...` or under `/static/`, `/assets/`,
  `/resources/` are cached unconditionally (often overriding `Cache-Control`).
- **Per-user authenticated pages** worth stealing: `/my-account`, `/account/settings`, `/billing`,
  `/api/me`, pages that print an API key, CSRF token, or PII.
- **Origin routing that tolerates odd URLs**: `/my-account/anything.css`, `/my-account;x.js`, or a
  traversal still returns the account page (200) rather than 404.

## 2. Where it hides

Any CDN-fronted application with authenticated pages: account/profile/billing/settings, API-key and
OAuth-client pages, password-reset confirmation pages that echo a token, and JSON endpoints returning
session-bound data. The best targets return a per-user secret in the body AND are reachable via a URL the
cache will store. Frameworks that loosely resolve paths (Express trailing segments, Spring suffix
matching, Tomcat matrix `;` parameters, PHP `PATH_INFO`) are prime origins; Cloudflare/Akamai/Fastly are
prime caches.

## 3. Test methodology (two-account, cache-buster-safe)

1. **Find the cache + a secret page.** Confirm a cache (status headers) and an authenticated page that
   prints a secret. Note the cache rules (which extensions/dirs get cached).
2. **Probe the discrepancy with a cache-buster.** On your OWN authenticated session, request the secret
   page with a WCD suffix AND a unique buster so you don't pollute the live cache, e.g.
   `/my-account/wcd<rand>.css`, `/my-account;wcd<rand>.js`, `/static/..%2f..%2fmy-account?b=<rand>`. Does
   the origin still return your account page (200)? Try the four classes: path-mapping (trailing segment),
   delimiters (`;`,`?`,`#`,`%23`,`%0a`,`%0d`,`%00`,`\`, raw + encoded), delimiter-decoding, normalization
   (traversal). Test a range of extensions (`.css .js .ico .png .exe ...`).
3. **Confirm caching (safely, your own data).** Request the same URL twice; a second `X-Cache: hit` /
   `Age` with your own private body proves the cache stored an authenticated response. Then re-request
   with NO cookies (fresh client) and confirm you get YOUR data back from the cache (proof it is
   cacheable and readable unauthenticated).
4. **Pick the delimiter/extension/traversal that works** on the real (non-buster) path.
5. **Exploit** (lab/authorized only): deliver the crafted URL to the victim (exploit server / social
   engineering) so THEIR request caches THEIR page, then request it yourself within the TTL and read the
   secret. Never do this against a real user outside an authorized test.
6. **Prove impact**: show the victim's secret served from cache to an unauthenticated requester.

## 4. Known techniques (summary)

**Static-extension rules:** path-mapping (`/account/x.css` -> origin `/account`); delimiters
(`/account;x.css`, `?`,`#`,`%23`,`%0a`,`%0d`,`%00`,`\`, raw + percent-encoded); delimiter-decoding (origin
decodes `%3b` to `;` before routing). Detail in `references/discrepancies-and-delimiters.md`.

**Static-directory rules:** normalization discrepancies - traversal resolved on one side only
(`/static/..%2f..%2faccount`), origin-side vs cache-side. Detail in
`references/discrepancies-and-delimiters.md`.

**Methodology + CDN specifics:** cache-buster hygiene, cache-status detection, the two-account safe
confirmation, Cloudflare's cached-extension list and Cache Deception Armor (+ `.avif` bypass), the
origin-delimiter random-suffix probe. Detail in `references/detection-and-cdn-specifics.md`.

**Escalation (Doyhenard):** arbitrary WCD and arbitrary cache POISONING via key normalization and
front-end/back-end delimiters (`#` on Azure), "Cache-What-Where". Detail in
`references/arbitrary-wcd-and-poisoning.md`.

**Impact:** read another user's API key / session token / CSRF token / PII from the cache; auth bypass
(cached authenticated content served to the unauthenticated); privilege escalation; CSRF-defense bypass.
Real: PayPal PII ($3k), OpenAI/ChatGPT JWT account takeover.

## 5. Common false positives

- **The cached page is yours, served to you.** Getting an `X-Cache: hit` for your own page in your own
  session is not WCD; the finding is the private page served to a DIFFERENT (unauthenticated) client, or
  (in a lab) the victim's page. Confirm with a fresh no-cookie client.
- **The origin returns 404/redirect for the odd URL.** No path-mapping/delimiter/normalization
  discrepancy exists; the origin does not route the crafted URL to the authenticated page.
- **Response is not actually cached.** The suffix made the origin serve the page, but the cache did NOT
  store it (`X-Cache: miss` on the second request, no `Age`, `Cache-Control: no-store` honored). No WCD.
- **Non-sensitive page cached.** You cached a page with no secret; demonstrate a real per-user secret
  (API key, token, PII) to have impact.
- **Self-only / buster-only.** You only ever cached under a unique buster you chose; show the real
  (deliverable) URL caches a victim's page.
- **Cache keys on the full path (no discrepancy).** If the cache and origin agree on the path, there is
  no seam to exploit.

## 6. Reporting

Lead with the **discrepancy class** (path-mapping / delimiter / delimiter-decoding / normalization) and
the **impact** (the victim's API key / session / CSRF token / PII read from the cache unauthenticated).
Show the crafted URL, the origin's authenticated 200 response, the cache-status headers proving it was
stored (`X-Cache: hit`, `Age`), and the unauthenticated read of the secret (in a lab, the victim's data;
in your own testing, your own data via a fresh client, with a note that a real victim would be deliverable
via the exploit server). Emphasize you used a cache-buster and two of your own accounts and never cached a
real user's data. State severity as cross-user data exposure / account takeover / auth bypass, not "cache
misconfiguration". Give the fix: cache by content type + explicit `Cache-Control: public`, never by
extension/directory; authenticated responses `Cache-Control: no-store, private` honored by the cache;
normalize paths and delimiters identically on both layers or reject ambiguity (origin returns 404/redirect
for unexpected suffixes); never cache a response with `Set-Cookie`; vary the cache key by `Authorization`;
enable Cloudflare Cache Deception Armor / content-type Cache Rules. Detail in
`references/reporting-and-prevention.md`.

## 7. Sources

See `sources.md` for the full list (6 sources, 6 extracted notes) with links.
