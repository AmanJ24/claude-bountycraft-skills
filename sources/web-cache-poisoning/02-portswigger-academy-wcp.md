# PortSwigger Web Security Academy - Web cache poisoning topic
Source: https://portswigger.net/web-security/web-cache-poisoning
Scraped: 2026-11-29

## Definition + two phases
An attacker exploits server+cache behavior so a harmful HTTP response is served to other users.
Phase 1: elicit a response from the back-end that contains a dangerous payload. Phase 2: get that
response cached and served to victims. Delivers XSS, JS injection, open redirect, etc.

## Cache keys
Cache compares a predefined subset of the request (the **cache key** = typically request line +
`Host`). Everything else is **unkeyed** and ignored. A matching key -> the cached response is served
to all subsequent matching requests until it expires.

## Impact factors
(1) What you can get cached (impact = how harmful the payload is; often chained with other bugs).
(2) Traffic on the affected page (home page of a major site = thousands of victims). Cache-entry
duration doesn't cap impact - you can script re-poisoning indefinitely.

## Constructing an attack
1. **Identify + evaluate unkeyed inputs** - add random header/cookie inputs, observe response effect;
   Param Miner "Guess headers" automates it. ALWAYS add a cache-buster when testing live so you don't
   serve your response to real users.
2. **Elicit a harmful response** - find an unkeyed input reflected unsanitized or used to generate
   other data (a URL, a script src).
3. **Get the response cached** - depends on file extension, content-type, route, status code, response
   headers; experiment to learn the cache's rules.

## Two sub-classes (the lab families)
- **Exploiting cache design flaws** - unkeyed header/cookie reflected -> cached XSS/redirect; multiple
  unkeyed headers chained; unkeyed input used in a resource import.
- **Exploiting cache implementation flaws** - the cache key is computed in a flawed way: unkeyed query
  string, cache-key normalization (case/encoding), cache parameter cloaking (`?param;excluded=` or a
  cloaked `callback`), fat GET (body param overriding query when the cache keys only the query),
  cache-key injection, internal cache, cache-poisoning via a normalized key.

## Prevention
Disable caching, or cache only truly-static responses; don't take input from headers/cookies; audit
with Param Miner; if excluding something from the key for performance, REWRITE the request instead;
don't accept fat GET; patch client-side vulns even if "unexploitable" (cache quirks may expose them);
vet CDN/third-party supported headers and disable unneeded ones.
```
