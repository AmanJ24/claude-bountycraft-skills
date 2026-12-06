# Cache-key implementation flaws (Web Cache Entanglement)

The advanced class: the request line + Host are keyed, so a payload there is normally a cache-buster.
BUT caches TRANSFORM keyed components before keying (exclude query/params/port, normalize encoding),
creating unkeyed attack surface inside keyed components. Exploit the gap between what's keyed and what
reaches the app. First get a cache oracle and probe key handling (recognizing-and-methodology.md).

## Unkeyed port
`Host` is keyed but some caches drop the port from the key. `Host: site.com:1337` -> port reflected
into a redirect `Location` but keyed as `site.com` -> DoS (dud port redirect served to all). If a
non-numeric port is accepted -> XSS payload in the port.

## Unkeyed query string
The whole query is excluded from the key. A reflected-XSS param payload is cached and served on the
plain URL (reflected -> stored, mass victims). Detection is hard (query changes don't change the
cached response -> the page looks static and reflected XSS looks absent). Cache-bust via a keyed
header or a path-normalization variant.

## Unkeyed query parameter
Only specific params excluded (analytics/UTM, e.g. `utm_content`). Exploitable if the page handles the
FULL URL unsafely (reflects the whole query somewhere).

## Cache parameter cloaking (cache vs app parse the query differently)
- **Extra `?`:** `?example=123?excluded_param=PAYLOAD` - the cache treats the 2nd `?` as a new param
  and excludes it; the server takes only the FIRST `?` as a delimiter, so `example` = the whole rest
  incl. PAYLOAD. Payload reaches the gadget without entering the key.
- **Rails `;` delimiter + duplicate precedence:** `?keyed=abc&excluded=123;keyed=PAYLOAD` - the cache
  splits on `&` only (key has `keyed=abc`, drops `excluded...`); Rails also splits on `;`, producing a
  DUPLICATE `keyed`, and gives the LAST one precedence -> app value = PAYLOAD, cache key = `abc`.
  Especially powerful on JSONP `callback=` (override the executed function -> arbitrary JS).

## Fat GET
The HTTP method/body is unkeyed. `GET /?param=innocent` with body `param=bad-stuff` -> cache keys the
request line (`param=innocent`), the server reads the param from the BODY (`bad-stuff`). If GET-with-
body isn't accepted, add `X-HTTP-Method-Override: POST` (if that header is unkeyed).

## Dynamic content in resource imports
A `.css`/`.js` reflects the query into an `@import`/statement. Inject CSS to exfiltrate data from any
page importing it; if the importing page has no `doctype`, you can sometimes poison even a "static"
CSS by triggering a server error that reflects the excluded param:
`GET /style.css?excluded=alert(1)%0A{}*{color:red;}`.

## Normalized cache keys (revive "unexploitable" reflected XSS)
Reflected XSS is often dead because browsers URL-encode the payload chars. If the cache NORMALIZES
encoding when keying, then `?param="><test>` and `?param=%22%3e%3ctest%3e` share a key. Poison with
the UNENCODED payload (via Repeater). The victim's browser sends the ENCODED form, which normalizes to
the SAME key -> the stored unencoded XSS is served and executes. [PRACTITIONER lab]

## Cache key injection (keyed-header client-side vuln -> stored) [EXPERT]
Keyed components are concatenated into the key string with an unescaped delimiter. Example key uses
`__`: inject `Origin: '-alert(1)-'__` -> key becomes `/path?param=123__Origin='-alert(1)-'__` and the
header's XSS is in the response. Lure the victim to
`GET /path?param=123__Origin='-alert(1)-'__` (which produces the SAME key) -> they're served the
poisoned XSS. Exploits a client-side vuln in a KEYED header that is otherwise unexploitable.

## Internal / fragment cache (keyless) [EXPERT]
An app-level cache stores reusable response FRAGMENTS with NO cache key. Every response containing a
fragment reuses it, even across totally different pages -> poisoning a common fragment (e.g. a header/
import snippet) with one basic `Host`-header request poisons EVERY page for EVERY user. Identify by:
input from a PREVIOUS request mixed into the current response, or your input appearing on pages you
never injected. NO cache-buster is possible -> test ONLY with a domain you control; think before each
request.

**Diagnosing which layer caches which fragment:** a page may reflect the SAME unkeyed input (e.g.
`X-Forwarded-Host`) into several URLs at once (canonical link, `analytics.js` import, `geolocate.js`
import). If the external cache keys that header, those reflections each return YOUR value on a MISS and
look uncached (every request shows its own marker). But a different sink may be served by an INTERNAL
fragment cache that is unkeyed on that header AND unkeyed on the query string: it flips to your value
and then PERSISTS for clean (no-header, cache-buster-free) requests. So when one reflection "won't
cache", probe the OTHER reflected sinks separately and resend WITHOUT the header + WITHOUT the
cache-buster - the one that stays poisoned is the internally-cached fragment you poison for everyone.
(PortSwigger "Internal cache poisoning", EXPERT: poison `//HOST/js/geolocate.js` via `X-Forwarded-Host`
while the externally-keyed `analytics.js`/canonical reflections reset each request.)

## Underscore header cache-key bypass
If the cache keys the dashed `X-Forwarded-Host`, send the underscore form `X_Forwarded_Host` - the
backend collapses both to `HTTP_X_FORWARDED_HOST` (same value honored) while the cache sees a
different, unkeyed header.
