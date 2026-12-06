# Web Cache Poisoning - Eval

Agent-driven live on the user's authorized PortSwigger session (same-origin `fetch`/`XHR` in the
lab page JS context + exploit-server STORE). Research/methodology validation only; authorized
PortSwigger labs only. Per the user's hard-labs rule, this eval drives the EXPERT labs and the
trickiest practitioner labs, and documents harness limits rather than grinding the easy ones.

## Result: 4 GREEN (3 of the 4 EXPERT labs) + 3 harness-blocked

| Lab | Level | Result |
|-----|-------|--------|
| Web cache poisoning with an unkeyed header | PRACTITIONER | GREEN (baseline, proves fetch-driven WCP) |
| Internal cache poisoning | EXPERT | GREEN |
| Web cache poisoning to exploit a DOM vuln via a cache with strict cacheability | EXPERT | GREEN |
| Combining web cache poisoning vulnerabilities | EXPERT | GREEN |
| Cache key injection | EXPERT | BLOCKED (harness) |
| URL normalization | PRACTITIONER | BLOCKED (harness) |
| Web cache poisoning via a fat GET request | PRACTITIONER | BLOCKED (harness) |
| unkeyed-cookie / multiple-headers / targeted-unknown-header / unkeyed-query / unkeyed-param / param-cloaking | PRACTITIONER | not driven (same XFH/query pattern as the GREEN labs; skipped per hard-labs rule. unkeyed-cookie additionally needs a cookie the extension can't set) |

## Working pattern (confirmed)
1. `fetch('/', {headers:{'X-Forwarded-Host': EVIL}})` - fetch CAN set `X-Forwarded-Host`,
   `X-Forwarded-Scheme`, `X-Host`, `X-Original-URL` (incl. a backslash value), `Pragma`, and other
   custom/`X-*` headers. It CANNOT set `Host`, `Cookie`, `Origin`, `User-Agent`, `Accept-Encoding`
   (forbidden-header names the browser silently drops).
2. The browser's own HTTP cache replays a poisoned `max-age` response and confounds local reads
   -> use `fetch(url, {cache:'no-store'})` on every probe so each request actually hits the server.
3. Oracle: labs exposing `X-Cache: hit/miss` + `Age` + `Cache-Control` are directly driveable;
   read the specific reflected value (import host, `data.host`) as the poison marker.
4. Poison is per-TTL: the entry (`max-age=30`) expires every 30s and whoever requests next
   repopulates it. The victim bot sends clean (no-header) requests, so WIN the repopulation race
   continuously: loop the poison request every ~350ms for longer than the victim's visit interval
   so the victim lands on a poisoned entry.
5. The poisoned page's `alert(...)` also fires in the agent's own tab on navigation (blocks it) -
   verify solved-state via `fetch('/')` + the `is-solved` class instead of rendering the page.

## Per-lab notes

### GREEN - unkeyed-header (PRACTITIONER, baseline)
`X-Forwarded-Host` -> `//HOST/resources/js/tracking.js` import. Stored `alert(document.cookie)` at
`/resources/js/tracking.js` on the exploit server; sustained poison loop; victim solved. Proves
fetch-driven WCP works when the lab caches `/` and exposes `X-Cache`.

### GREEN - internal cache poisoning (EXPERT)
Three XFH-reflected URLs on `/`: canonical link, `analytics.js` import (both externally cached,
XFH-KEYED -> each request reflects its own value, looks uncached), and `//HOST/js/geolocate.js`
import which is cached SEPARATELY by an internal FRAGMENT cache that is XFH-UNKEYED and
query-UNKEYED. Stored `alert(document.cookie)` at `/js/geolocate.js`; poisoning `GET /` with XFH
flipped the internal geolocate fragment to the exploit server and it persisted for clean requests
(unkeyed) -> victim solved. Key lesson: when one reflected URL looks "uncacheable" check the
OTHER reflected sinks - a fragment can be cached by a different layer with a different key.

### GREEN - DOM vuln via strict cacheability (EXPERT)
Inline `data={"host": XFH}`; `initGeoLocate('//'+data.host+'/resources/json/geolocate.json')`;
`geolocate.js` does `div.innerHTML = 'Free shipping to ' + j.country`. Poisoned XFH -> victim's
browser fetches the JSON from the exploit server (served with `Access-Control-Allow-Origin: *` for
the cross-origin fetch) -> `{"country":"<img src=x onerror=alert(document.cookie)>"}` -> innerHTML
DOM XSS. Strict cacheability did not block the poison. Victim visits ~1/min; two ~38s poison
passes covered it.

### GREEN - combining vulnerabilities (EXPERT)
Dual-poison chain:
- (A) `GET /?localized=1` + `X-Forwarded-Host: exploit-server` imports a malicious
  `translations.json` (served CORS `*`). Its Spanish entry's `"View details"` translation is
  `</a><img src=1 onerror='alert(document.cookie)' />`; the DOM sink `translate()` does
  `el.innerHTML = dict[k]`.
- The sink is gated on `lang != 'en'`, but the victim is English. So (B) `GET /` +
  `X-Original-URL: /setlang\es` (BACKSLASH) returns a CACHEABLE 302 to `/setlang/es` (the direct
  `/setlang/es` response carries `Set-Cookie` and is NOT cacheable; the server normalizes the
  backslash via a redirect, and THAT 302 is cacheable). The poisoned `/` forces the English victim
  through `/setlang/es` (sets `lang=es`) and onto the poisoned `/?localized=1`.
- Kept BOTH cache entries poisoned in one loop until the ~1/min victim fired. All vectors
  (`X-Forwarded-Host`, `X-Original-URL` with a backslash value) are fetch-settable.
- NOTE: this "unkeyed input flips the response + a cacheable redirect flips a gated client-side
  sink, chained across two cache entries" pattern was a gap in the skill -> backfilled (step 7).

### BLOCKED (harness) - cache key injection (EXPERT)
Two issues, both harness/tooling, not a skill defect: (1) every network request (both `fetch` and
`XHR`) issued from this lab's page context DETACHES the extension's CDP debugger session
("Detached while handling command"), so crafted requests can't be sent in-agent at all; (2) the
solution needs CRLF response-header injection via the `Origin`, injected through a `$$`-delimited
cache-key-injection URL and read with `Pragma: x-get-cache-key` - an inherently Burp-shaped
response-splitting attack. Drive via Burp Repeater.

### BLOCKED (harness) - URL normalization (PRACTITIONER)
The server reflects the RAW received path bytes; the browser URL-encodes `<`,`>`,`"` before
sending (`fetch('/raw<b>')` -> server sees `%3Cb%3E`). The attack requires transmitting raw
unencoded `<script>` bytes in the URL so the cache's normalization makes the attacker's unencoded
request share a key with the victim's encoded one - which `fetch`/`XHR` cannot do (they always
encode the URL). Drive via Burp/curl. Not a skill defect.

### BLOCKED (harness) - fat GET (PRACTITIONER)
Requires a GET request carrying a body (`X-HTTP-Method-Override` + body param in the cache key).
`fetch`/`Request` with GET+body throws "Request with GET/HEAD method cannot have body"; XHR drops
the GET body too. Drive via Burp. Not a skill defect.
