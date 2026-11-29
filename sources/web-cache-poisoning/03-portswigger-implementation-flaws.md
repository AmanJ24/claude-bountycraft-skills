# PortSwigger Academy - Exploiting cache implementation flaws (from Web Cache Entanglement)
Source: https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws
(Based on Kettle's "Web Cache Entanglement", BlackHat USA 2020)
Scraped: 2026-11-29

## The core idea: cache-key TRANSFORMATIONS create unkeyed attack surface in KEYED components
The request line + Host are usually keyed, so classic payloads there act as cache-busters. BUT caches
transform keyed components before storing the key: exclude the query string, filter specific params,
drop the port, normalize encoding/case. The discrepancy between what's written to the KEY and what's
passed to the APPLICATION (from the same input) is the whole exploit class.

## Cache-probing methodology
1. **Find a cache oracle** - a cacheable endpoint that signals hit/miss (a header like `X-Cache`/
   `Cache-Status`/`Age`, dynamic-content change, or timing) and ideally reflects the full URL + a param.
   Akamai: `Pragma: akamai-x-get-cache-key` prints `X-Cache-Key` in the response.
2. **Probe key handling** - send two similar requests; does input X get excluded from the key? (port,
   query string, specific params, normalization). Confirm the full value still reaches the app.
3. **Identify an exploitable gadget** - reflected XSS, open redirect, dynamic resource import. Cache
   poisoning turns a REFLECTED (self-only) bug into a STORED one served to everyone on the normal URL.

## Cache-key flaw catalogue (the labs)
- **Unkeyed port**: `Host: site.com:1337` - port excluded from key but reflected into a redirect
  `Location` -> DoS (dud port) or XSS if a non-numeric port is accepted.
- **Unkeyed query string** [PRACTITIONER]: entire query excluded from key -> a reflected-XSS param
  payload is cached and served on the plain URL. Detection: query changes don't change the (cached)
  response; use a cache-buster in a KEYED HEADER instead (`Accept-Encoding: gzip, deflate, cachebuster`
  / `Accept: */*, text/cachebuster` / `Cookie: cachebuster=1` / `Origin: https://cb.site.com`), or a
  path-normalization discrepancy (`//`, `/%2F`, `/index.php/xyz`, `/(A(xyz)/` all hit `GET /`).
- **Unkeyed query parameter** [PRACTITIONER]: only specific params excluded (analytics/UTM, e.g.
  `utm_content`); exploitable if the page handles the FULL URL unsafely.
- **Cache parameter cloaking** [PRACTITIONER]: cache and app parse the query differently.
  `?example=123?excluded_param=payload` - cache sees 2 params and drops the 2nd; server takes only the
  first `?` as delimiter so `example` = the whole rest incl. payload. Rails variant:
  `?keyed=abc&excluded=123;keyed=PAYLOAD` - cache splits on `&` only (drops `excluded...`), Rails
  splits on `;` too and gives the LAST duplicate `keyed` precedence -> keyed value in cache = `abc`,
  in app = PAYLOAD. Powerful on JSONP `callback=` (override the executed function).
- **Fat GET** [PRACTITIONER]: HTTP method/body unkeyed - `GET /?param=innocent` with body
  `param=bad-stuff` -> cache keys the request line, server takes the param from the body. Encourage
  with `X-HTTP-Method-Override: POST` if GET-with-body isn't accepted.
- **Dynamic content in resource imports**: a `.css`/`.js` that reflects the query into an `@import`
  -> inject CSS to exfil data; sometimes poison a static CSS (no doctype) via a server error that
  reflects the excluded param.
- **Normalized cache keys** [PRACTITIONER]: cache normalizes URL-encoding in the key, so
  `?param="><test>` and `?param=%22%3e%3ctest%3e` share a key. Poison with the UNENCODED payload via
  Repeater; the victim's browser sends the encoded form, which normalizes to the same key -> the
  stored unencoded XSS is served. Turns "unexploitable" (browser-encodes) reflected XSS into a real one.
- **Cache key injection** [EXPERT]: keyed components are concatenated into the key string without
  escaping the delimiter. `Origin: '-alert(1)-'__` -> key `/path?param=123__Origin='-alert(1)-'__`;
  lure the victim to `GET /path?param=123__Origin='-alert(1)-'__` (same key) -> served the poisoned
  XSS. Exploits a client-side vuln in a KEYED header.
- **Internal (application-level) cache poisoning** [EXPERT]: app caches reusable response FRAGMENTS
  with NO cache key -> one basic `Host`-header poison affects EVERY page for EVERY user. Identify by:
  input from a previous request mixed into the current response, or your input appearing on pages you
  never injected. Test ONLY with a domain you control (no cache-buster possible -> easy to poison real
  users).

## Safety
Always cache-buster on external caches; on keyless internal caches use only attacker-controlled
domains and think before each request.
```
