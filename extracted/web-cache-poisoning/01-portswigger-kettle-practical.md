# Extract: Kettle - Practical Web Cache Poisoning (foundational)

- **Vuln type / sub-variant:** Unkeyed-header poisoning -> cached XSS/redirect/import-hijack/DOM-XSS; route poisoning; chaining unkeyed inputs; internal+nested cache poisoning.
- **Target type:** Any page behind a shared cache (CDN Cloudflare/Akamai/Fastly, Varnish, or framework cache like Drupal) that reflects a header/cookie into the response.
- **Recon signal:** An unkeyed input (header/cookie) changes the response but is ignored by the cache (Param Miner finds it); a response with a cached payload persists for other users.
- **Root cause:** Cache key = subset of the request (request line + Host); anything else (X-Forwarded-Host, X-Host, X-Forwarded-Scheme, X-Original-URL) is unkeyed, so a response difference it triggers is stored and served to everyone.
- **Exploitation steps:** identify unkeyed input (with cache-buster so you don't poison real users) -> elicit a harmful response (XSS payload in an og:image/canonical/script-src, or a redirect) -> get it cached (right page/extension/status; time it with Age+max-age) -> served to all.
- **Bypasses used:** `X-Forwarded-Host: a."><script>...`; `X-Host` -> script import; `X-Forwarded-Host` + `X-Forwarded-Scheme` chained -> arbitrary redirect; X-Original-URL path override (+ Drupal open redirect `?destination=https://evil\@site`) -> persistent redirect hijack + internal->external nested poisoning (CVE-2018-14773).
- **Impact:** Mass stored XSS, redirect-to-malware/phishing, CSRF-token theft, Open Graph/social hijack, redirect tens of millions of Firefox users (SHIELD).
- **Bounty:** multiple (Unity rewarded well, Mozilla $1,000).
- **One-line lesson:** An unkeyed header that reflects into the response is a self-only bug UNTIL the cache stores it and serves it to everyone on the normal URL; without cache poisoning, header-XSS is unexploitable (you can't make a victim send a custom cross-domain header).
- **Source:** PortSwigger Research - Kettle, Practical Web Cache Poisoning. https://portswigger.net/research/practical-web-cache-poisoning
