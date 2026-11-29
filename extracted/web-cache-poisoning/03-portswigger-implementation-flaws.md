# Extract: PortSwigger - Exploiting cache implementation flaws (Web Cache Entanglement)

- **Vuln type / sub-variant:** Cache-key flaws - unkeyed port, unkeyed query string [lab], unkeyed param [lab], parameter cloaking [lab], fat GET [lab], dynamic resource import, normalized keys [lab], cache-key injection [EXPERT lab], internal cache [EXPERT lab].
- **Target type:** Sites/CDNs that TRANSFORM keyed components when building the cache key (exclude query/params/port, normalize encoding); app-level fragment caches.
- **Recon signal:** A cache ORACLE (hit/miss header, dynamic-content change, timing) that reflects the full URL + a param; a discrepancy between what's in the key and what reaches the app. Akamai `Pragma: akamai-x-get-cache-key` prints the key.
- **Root cause:** The cache key is computed from a transformed version of a keyed component, so a payload can ride in the keyed component while the key stays "normal" and shared with victims.
- **Exploitation steps:** find cache oracle -> probe key handling (what's excluded/normalized) -> chain a gadget (reflected XSS/open redirect/resource import). Cache-buster via a keyed header when the query is unkeyed.
- **Bypasses used:** unkeyed port `Host: site:1337`; keyed-header cache-busters (`Accept-Encoding: ...,cachebuster`); path normalization (`//`, `/%2F`, `/index.php/xyz`, `/(A(xyz)/`); param cloaking `?x=1?excluded=PAYLOAD` and Rails `?keyed=abc&excluded=1;keyed=PAYLOAD` (last-dup precedence) incl. JSONP `callback` override; fat GET body param + `X-HTTP-Method-Override: POST`; normalized-key unencoded-XSS poison; cache-key injection via unescaped delimiter in a keyed header (`Origin: '-alert(1)-'__`); internal fragment cache (no key -> one request poisons every page).
- **Impact:** Reflected->stored XSS served to all on the normal URL; "unexploitable" (browser-encoded / malformed-request / keyed-header) bugs made exploitable; internal cache = every page for every user from one request.
- **Bounty:** n/a (lab catalogue; from Kettle BlackHat 2020).
- **One-line lesson:** Cache-key TRANSFORMATIONS (exclude/normalize) create unkeyed attack surface inside KEYED components; the discrepancy between key and app input is the whole EXPERT-level exploit class.
- **Source:** PortSwigger - Exploiting cache implementation flaws. https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws
