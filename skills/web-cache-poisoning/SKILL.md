---
name: web-cache-poisoning
description: Use when a response is served through a shared cache (a CDN like Cloudflare/Akamai/Fastly, a reverse proxy like Varnish/Nginx, or a framework/application cache) and some part of the request that the cache IGNORES can change that response - an unkeyed header (X-Forwarded-Host, X-Host, X-Forwarded-Scheme, X-Forwarded-Server, X-Forwarded-Port, X-Original-URL, X-Rewrite-URL), an unkeyed cookie, or a keyed component the cache TRANSFORMS before keying (excludes the query string or specific params, drops the port, normalizes URL-encoding). Covers poisoning via unkeyed inputs reflected into XSS / open redirects / resource (script/CSS) imports / Open-Graph URLs / DOM sinks, chaining multiple unkeyed inputs, and cache-key implementation flaws (unkeyed port, unkeyed query string or parameter, cache parameter cloaking, fat GET, normalized cache keys that revive browser-encoded XSS, cache-key injection via unescaped key delimiters, and keyless internal/fragment caches that poison every page at once), plus cache-poisoned denial of service (CPDoS). Turns a reflected, self-only bug into a stored one served to every visitor of a legitimate URL. Research/methodology only: it does not send requests to live targets.
---

# Web Cache Poisoning

Synthesized from ~15 writeups and references (James Kettle's two foundational papers "Practical Web Cache Poisoning" (2018) and "Web Cache Entanglement: Novel Pathways to Poisoning" (2020), the PortSwigger Academy web-cache-poisoning topic and its ~15 labs including both EXPERT cache-key-injection and internal-cache labs, Intigriti's guide, and a disclosed real finding: Kettle's HackerOne CPDoS #409370). Every pattern traces to `sources.md`.

**The one idea:** a shared cache decides two requests are "the same" by comparing a **cache key** (usually just the request line + `Host`), then serves one stored response to everyone whose key matches. Anything in the request **not** in the key is **unkeyed** and ignored by the cache. **Web cache poisoning = find an unkeyed input (or a keyed component the cache transforms away) that changes the response, make that changed response harmful, and get it cached so it is served to every other user who requests the normal URL.** Exploitation is always: **find an unkeyed input -> elicit a harmful response from it (XSS, open redirect, bad resource import, broken redirect for DoS) -> get that response stored in the cache -> it is distributed to all victims of the plain URL.**

This matters because it is a **distribution mechanism** that revives otherwise-dead bugs: an XSS that only fires when the victim sends a custom header (`X-Forwarded-Host`) is normally unexploitable (you can't make a cross-domain request carry a custom header), but once cached it fires for everyone on the homepage with no interaction. The impact is the payload's harm multiplied by the page's traffic (home page of a major site = thousands of victims), and it re-poisons indefinitely.

The find always needs a **cache-buster** so you don't poison real users while testing (a unique query param, or a unique value in a keyed header), and a **hit/miss oracle** (an `X-Cache`/`Cache-Status`/`Age`/`CF-Cache-Status` header, a dynamic-content change, or a timing difference) to confirm the response was cached.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. A real poison serves your response to other users, so prove it only on a sanctioned lab/target, always with a cache-buster (and for keyless internal caches, only with a domain you control), and never leave a live cache poisoned. See `../../CLAUDE.md`.

**Scope boundary:** this skill is "get a harmful response into a shared cache". The **payload** it distributes (the XSS, the open redirect) is the `xss`/other skill - WCP just makes a reflected one stored and mass-served. The **X-Forwarded-Host / Host-header** trust that also enables password-reset poisoning and routing bugs overlaps `access-control`/host-header attacks (here it is the unkeyed input). **SSRF** via X-Forwarded-Host (making the server fetch attacker URLs) overlaps `ssrf`. **Web Cache Deception** is the distinct twin (tricking the cache into storing a *victim's authenticated* page via path confusion like `/account/profile/wcd.css`, so the attacker reads it) - different mechanism, briefly cross-referenced in `references/exploitation-gadgets-and-impact.md`, not the focus here.

## 1. Recognize it

A WCP candidate needs (a) a shared cache in front of the page and (b) an unkeyed input (or transformed keyed component) that changes the response. Tells:
- **A cache is present**: `Age`, `X-Cache: hit/miss`, `Cache-Status`, `CF-Cache-Status`, `X-Served-By`, `Via`, a `Vary` header, or a CNAME to a CDN (`*.edgekey.net` Akamai, Cloudflare, Fastly).
- **An unkeyed header changes the response**: send `X-Forwarded-Host: canary` (and `X-Host`, `X-Forwarded-Scheme`, `X-Forwarded-Server`, `X-Forwarded-Port`, `X-Original-URL`, `X-Rewrite-URL`) with a cache-buster and look for `canary` reflected in a URL (og:image, canonical, script src), a redirect, or an error.
- **A keyed component is transformed**: the response for `?param=x` is served for `?param=y` (query excluded from key); the port in `Host: site:1337` is reflected but a portless request gets the same cached response (port excluded); an encoded and unencoded payload share a cache entry (normalized key).
- **Dynamic content that looks static** (a page that caches so hard a changed param never changes the response) - a sign the query string is unkeyed, which can mask reflected XSS.

Use **Param Miner** ("Guess headers") to enumerate unkeyed headers/cookies automatically; always add a cache-buster. See `references/recognizing-and-methodology.md`.

## 2. Where it hides

High-traffic cacheable pages (home pages, landing pages), anything behind a CDN added "just for SSL/DDoS", apps that reflect `X-Forwarded-Host` into generated URLs (SaaS multi-tenant routing, Open Graph tags, canonical links, script imports), PHP/Drupal/Symfony/Zend apps (which silently support `X-Original-URL`/`X-Rewrite-URL`), sites that exclude the query string or UTM params from the cache key, JSONP endpoints (`callback=`), resource files (`.css`/`.js`) that reflect the query, and any app-level fragment cache. The best targets return a cacheable response AND reflect an unkeyed input into something executable or navigational.

## 3. Test methodology

1. **Confirm a cache + get an oracle.** Find a hit/miss signal (`X-Cache`/`Age`/timing). For a known CDN, read its docs (Akamai: `Pragma: akamai-x-get-cache-key` prints the key).
2. **Enumerate unkeyed inputs** with a cache-buster: fuzz headers (Param Miner) and cookies; note any that change the response. If the query string itself is unkeyed, cache-bust via a **keyed header** (`Accept-Encoding: gzip, deflate, cachebuster`, `Origin:`, `Cookie: cb=1`) or a path-normalization variant (`//`, `/%2F`, `/index.php/x`).
3. **Probe key handling** (for implementation flaws): is the port / query string / a specific param excluded from the key? is input normalized (URL-encoding, case)? Send two requests and compare via the oracle. The exploit lives in the gap between what is keyed and what reaches the app.
4. **Elicit a harmful response** from the unkeyed input: XSS (reflect into HTML/attribute/script), open redirect, resource-import hijack, or a broken redirect (DoS). Chain two unkeyed inputs if one alone is inert.
5. **Get it cached.** Confirm the oracle shows a hit; verify by re-sending WITHOUT the malicious input (and ideally from a clean browser) - if the payload persists, it's cached. Time the poison to the cache's expiry (`Age` + `max-age`) to catch the real (cache-buster-free) URL.
6. **Prove impact** on the plain URL and clean up (don't leave a live cache poisoned). See `references/exploitation-gadgets-and-impact.md`.

## 4. Known techniques (summary)

**Design flaws (unkeyed inputs):**
- Unkeyed header reflected into a URL -> cached XSS / redirect / script-import hijack (`X-Forwarded-Host`, `X-Host`).
- `X-Original-URL`/`X-Rewrite-URL` path override -> serve wrong page / internal-cache poisoning (+ WAF/auth bypass).
- Chaining unkeyed inputs (`X-Forwarded-Host` + `X-Forwarded-Scheme` -> arbitrary redirect).
- Open Graph / canonical / DOM-attribute poisoning; route poisoning on SaaS.

**Implementation flaws (cache-key transformations):** unkeyed port, unkeyed query string, unkeyed query parameter, **parameter cloaking** (`?x=1?excluded=PAYLOAD`; Rails `;` + last-dup precedence; JSONP `callback` override), **fat GET** (body param + `X-HTTP-Method-Override: POST`), dynamic resource import (CSS/JS), **normalized cache keys** (unencoded payload poison matches the victim's encoded request - revives "unexploitable" reflected XSS), **cache-key injection** (unescaped key delimiter, EXPERT), **internal/fragment cache** (keyless - one request poisons every page, EXPERT), **underscore header bypass** (`X_Forwarded_Host` keyed-bypass).

**Impact variants:** mass stored XSS, open-redirect-to-phishing/malware, CSRF-token theft via redirect, Open-Graph/social hijack, and **CPDoS** (cache a broken redirect / dud port / error page -> page down for everyone).

Full detail and payloads in `references/unkeyed-input-poisoning.md` and `references/cache-key-flaws.md`.

## 5. Common false positives

- **The input changes the response but you can't get it CACHED** (response is `private`/`no-store`, or the page/route/content-type isn't cacheable) - not exploitable until you find a cacheable target. (But don't trust `Cache-Control: no-cache` alone - test it.)
- **Works in Burp but not an unproxied browser** - the two requests differ in a KEYED part (Param Miner's cache-buster, or `Accept-Encoding` is keyed and Burp rewrote it). Match the keys; it's not a real finding until it reproduces for a normal browser on the plain URL.
- **The unkeyed input is reflected but harmless** (encoded, in a non-executed context, no gadget) - no impact.
- **A hit/miss header exists but the payload isn't actually stored** - verify by re-requesting without the payload.
- **Web cache DECEPTION mistaken for poisoning** - deception stores a victim's authenticated page for the attacker to read; it's a different bug (path confusion), not response poisoning.
- **You poisoned only your own cache-buster URL** - prove it on the real URL (timed to expiry) before claiming impact.

## 6. Reporting

Lead with the **cache + the unkeyed input (or cache-key transformation)**, the **harmful response** it produces, and **proof it was cached** (the hit oracle, and the payload served to a request WITHOUT the malicious input / in a clean browser). State the **gadget and impact** (stored XSS to every visitor / open redirect / CPDoS), the **affected URL and its traffic**, and that it re-poisons. Include the raw poison request, the cached poisoned response, and the clean-request confirmation. Give the fix: disable caching or cache only truly-static responses; strip or key the unkeyed input (don't exclude things from the key - rewrite the request instead); reject fat GET; patch the client-side gadget even if it looks unexploitable. Always clean up the poisoned entry. See `references/prevention-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (5 sources, 5 extracted notes) with links.
