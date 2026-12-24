# Web Cache Deception: Path Confusion, Delimiters, and Static-Extension Tricks

Source URL: https://payloadplayground.com/blog/web-cache-deception-guide
Author: Payload Playground, 2026-04-10
Scraped: 2026-12-24

---

WCD is the inverse of cache poisoning: instead of corrupting a cached resource served to everyone, you trick a shared cache into storing a VICTIM's private authenticated response under a URL YOU control, then request that URL yourself to read their account page / API key / CSRF token / session-bound data. No XSS, no token theft, just a discrepancy between how the cache and origin interpret the same path. The bug lives in the DISAGREEMENT between cache and origin, not in either alone.

## Root cause: caching rules vs routing rules
Caches decide whether to store using fast syntactic rules (static extension .css/.js/.jpg, a path prefix /static//assets/, or Cache-Control). Origins route using normalization that ignores trailing segments, collapses slashes, or strips suffixes. WCD = a URL the cache classifies as a cacheable static asset while the origin resolves it to a dynamic authenticated handler.

Impact: an unauthenticated attacker reads another user's private response by requesting a self-chosen URL. Severity scales with the page (PII, password-reset tokens, API keys, anti-CSRF tokens).

## Technique 1: Path confusion (appended segments) - the original vector
Many frameworks ignore a path segment appended after a valid route:
  GET /account/settings/nonexistent.css  Cookie: session=<victim>
If the origin routes it to /account/settings (ignores the trailing segment), it returns the authenticated page; the cache sees .css + 200 and caches it. Attacker then fetches the same URL unauthenticated. Test forms: /account;foo.css, /account%2f%2e%2e%2fx.css, /account/..%2fsettings.css, /account/x.js. Routers differ (Express ignores some trailing paths, Spring suffix-sensitive, PHP PATH_INFO loose).

## Technique 2: Delimiter discrepancies (modern, PortSwigger research)
Caches and origins disagree about which characters terminate a path. If the origin treats ; ? or an encoded newline as the path end while the cache treats it as a literal path char continuing to the extension:
  GET /api/account?;%0aignored.css  Cookie: session=<victim>
Tomcat historically used ; for matrix params and routed /api/account;jsessionid=x.css to /api/account; the cache key includes the whole ...x.css. Delimiters to fuzz (raw + percent-encoded): ; (matrix params, Tomcat/Java), %3f (encoded ?), %23 (encoded #), %0a/%0d (encoded newline/CR), %00 (null), \ (%5c, Windows origins). Confirm: a private 200 with cache headers (cf-cache-status: HIT, x-cache: HIT, Age) on a second request.

## Technique 3: Static-extension and static-directory mapping
Caches apply blanket rules: "cache anything ending in a known static extension" or "cache everything under /static/". If the origin strips/ignores the extension, you win:
  GET /profile.css  (origin maps to /profile)
  GET /profile.js?x=1  (query ignored origin-side, cached static)
  GET /static/..%2f..%2faccount  (cache sees /static/ prefix; traversal routes origin back to /account)
Test a wide extension list (.css .js .jpg .png .gif .ico .svg .woff .woff2 .ttf .map .txt .pdf).

## Technique 4: Confirming WITHOUT harming users
Only ever cache YOUR OWN response. Two accounts you control:
- Account A (victim role): authenticate, request the candidate WCD URL once.
- Cache check: immediately re-request the same URL with NO cookies (fresh client). If you get A's private data, the discrepancy is real and cacheable.
- Cache-buster hygiene: append a unique ?wcd=<random> while mapping so you don't pollute the live cache; drop it only for the final controlled proof.
A HIT status + the victim's content is the proof. Read Cache-Control/Vary/Age/vendor cache-status headers.

## High-value targets
Account/profile/billing (PII, card data), pages embedding an anti-CSRF token (caching it bypasses CSRF for the victim), API-key/OAuth-client/settings pages, password-reset confirmation pages echoing a token, JSON endpoints returning session-bound data (/api/me, /api/account).

WCD pairs with request-smuggling (same delimiter/normalization discrepancies) and is the conceptual sibling of web cache poisoning (both exploit the cache-key vs origin gap, opposite directions).

## Defenses
Cache by content type + explicit Cache-Control: public, not by extension; respect origin Cache-Control (authenticated responses: no-store, private); normalize paths identically on both layers or reject ambiguity (origin returns 404/redirect for unexpected suffixes); strict-match dynamic routes (disable Spring suffix matching, Tomcat matrix params, Express wildcard catch-alls); never cache responses with Set-Cookie; Cloudflare: Cache Rules on content type + bypass on auth cookies, not "cache everything by extension".
