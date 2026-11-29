# Recognizing a cache and the WCP methodology

## Is there a shared cache? (the prerequisite)
Look in the response for: `Age`, `X-Cache: hit|miss`, `Cache-Status`, `CF-Cache-Status`, `X-Served-By`,
`X-Cache-Hits`, `Via`, `Vary`, `Cache-Control`/`max-age`. A CNAME to a CDN is a strong tell
(`*.edgekey.net`/`*.akamaiedge.net` = Akamai, Cloudflare IPs, Fastly `X-Served-By: cache-...`). No
cache header does NOT mean no cache (Red Hat's Akamai cached a `Cache-Control: no-cache` response) -
always test.

## Get a cache oracle (hit/miss feedback)
You need to know when a response came from the cache vs the server:
- An explicit `X-Cache`/`Cache-Status`/`CF-Cache-Status: HIT|MISS`.
- `Age` increasing on repeat requests (served from cache).
- A dynamic value (timestamp, random id) that stays frozen = cached.
- Distinct response times (fast = cache hit).
- Akamai: `Pragma: akamai-x-get-cache-key` -> response includes `X-Cache-Key: ...` (read the exact key).
Ideally the oracle page reflects the full URL + a query param, so you can spot cache-vs-app parsing
discrepancies later.

## Always use a cache-buster while testing (do not poison real users)
Add something unique so your poisoned response is only served back to you:
- A unique query param: `?cb=<random>` (works when the query is KEYED).
- If the query string is UNKEYED, bust via a keyed HEADER instead:
  `Accept-Encoding: gzip, deflate, cachebuster` / `Accept: */*, text/cachebuster` /
  `Cookie: cachebuster=1` / `Origin: https://cb.vulnerable-website.com`.
- Or a path-normalization variant that the cache keys separately but the backend treats as `/`:
  Apache `//`, Nginx `/%2F`, PHP `/index.php/xyz`, .NET `/(A(xyz)/`.
Param Miner can add a static/dynamic cache-buster (incl. in headers) automatically.
For KEYLESS internal/fragment caches there is NO cache-buster - test only with a domain you control.

## The methodology (classic + implementation-flaw)
1. **Identify unkeyed inputs** - fuzz header/cookie names (Param Miner "Guess headers"); add random
   values and watch for a response change (reflection, different response, or a subtle downstream
   effect like a JS-generated request to your host). Use a cache-buster.
2. **Evaluate the input** - how is it processed? reflected unsanitized? used to build a URL / script
   src / redirect / routing decision?
3. **(implementation flaws) Probe key handling** - send two similar requests and use the oracle:
   is the port / query string / a specific param excluded from the key? is input normalized
   (URL-encode, case)? The exploit lives in the gap between the KEY and what reaches the APP.
4. **Elicit a harmful response** - make the input produce XSS / open redirect / bad import / broken
   redirect. Chain two unkeyed inputs if one alone is inert.
5. **Get it cached** - confirm a hit; verify by re-requesting WITHOUT the payload and in a clean
   browser. Time the poison to the cache's expiry (`Age`+`max-age`) to catch the real URL.
6. **Prove + clean up.**

## The common pitfall (works in Burp, not in a browser)
The two requests differ in a KEYED component. Usual causes: Param Miner's cache-buster is still on,
or `Accept-Encoding` is in the cache key and Burp's "remove unsupported encodings" rewrote it. Compare
the browser devtools request vs the Burp/Logger++ request and match the keys.
