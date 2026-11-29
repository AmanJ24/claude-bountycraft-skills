# Extract: PortSwigger Academy - Web cache poisoning topic

- **Vuln type / sub-variant:** The canonical 2-phase model + cache-key fundamentals + design-flaw vs implementation-flaw split.
- **Target type:** Cacheable pages (esp. high-traffic home pages) behind any shared cache.
- **Recon signal:** An unkeyed input (header/cookie) reflected/used in the response; a hit/miss indicator header.
- **Root cause:** Cache serves a stored response to any request with a matching cache key; unkeyed components are ignored, so an attacker's response difference persists.
- **Exploitation steps:** (1) identify + evaluate unkeyed inputs (Param Miner "Guess headers"; always cache-buster when testing live); (2) elicit a harmful response (reflected unsanitized / used to build a URL or script src); (3) get it cached (depends on extension/content-type/route/status/headers).
- **Bypasses used:** n/a (methodology); impact = payload harm x page traffic; re-poison indefinitely.
- **Impact:** XSS, JS injection, open redirect served to all page visitors (home page = thousands).
- **Bounty:** n/a (reference).
- **One-line lesson:** WCP is a DISTRIBUTION mechanism: find an unkeyed input that changes the response, make the harmful response get cached, and it is served to everyone on the legitimate URL.
- **Source:** PortSwigger Web Security Academy - Web cache poisoning. https://portswigger.net/web-security/web-cache-poisoning
