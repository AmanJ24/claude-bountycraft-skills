# Extraction: Rahul M S - PortSwigger path-delimiter WCD lab walkthrough (eval map)

- Vuln type / sub-variant: Delimiter-discrepancy WCD (`;`), end-to-end PortSwigger lab solution.
- Target type: PortSwigger lab; origin strips after `;`, cache keeps full path + caches .js (max-age=30).
- Recon signal: /my-account returns "Your API Key is: ..."; GET /my-account;wcd2.js -> 200 (origin maps to /my-account); first response X-Cache: miss, second (within 30s) X-Cache: hit + Age.
- Root cause: origin uses `;` as a path delimiter and ignores the rest; cache treats the full path as a .js file and caches it; the .js extension triggers the cache rule.
- Exploitation steps: (1) log in wiener:peter, see API key at /my-account; (2) GET /my-account;wcd2.js -> your account page, X-Cache: miss; (3) resend within 30s -> X-Cache: hit (cached); (4) exploit server: <script>document.location="https://LAB/my-account;wcd2.js"</script>; (5) DELIVER to victim carlos -> origin serves carlos's account page, cache stores it under the .js URL; (6) GET /my-account;wcd2.js UNAUTH within 30s -> carlos's API key; (7) submit.
- Bypasses used: `;` delimiter; test also ?, #, %23.
- Impact: steal carlos's API key (any user whose request is cached); auth bypass; privesc.
- Bounty: n/a (lab).
- One-line lesson: prove the delimiter discrepancy on your OWN account first (request /my-account;x.js twice, confirm X-Cache: hit with your data), then deliver the exploit so the victim's request populates the cache; the attacker never authenticates as the victim.
- EVAL NOTE: steps 1-3 (prove the discrepancy + caching on your own account) are driveable via curl; step 5 (deliver to victim carlos to cache HIS page) needs the exploit-server victim bot.
- Prevention: cache-key normalization incl. delimiters; no-store on authenticated responses; don't cache by extension when delimiter discrepancies exist; vary by Authorization.
- Source: Rahul M S, Exploiting Path Delimiters for WCD (PortSwigger lab walkthrough). https://1amrahul.medium.com/web-cache-deception-exploiting-path-delimiters-for-walkthrough-practitioner-0d69b3eb5ce4
