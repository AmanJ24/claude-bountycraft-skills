# Web Cache Deception - source candidates and scrape resolution

Queue 2, Tier 2, skill 1/4. Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).

## Scraped (6 source files, 15-20+ distinct techniques)
- 01 PortSwigger Academy WCD topic (methodology + 5-lab ladder: path-mapping, delimiters, delimiter-decoding, origin/cache normalization, static ext/dir rules) - https://portswigger.net/web-security/web-cache-deception
- 02 Omer Gil foundational WCD Attack (2017; PayPal $3k PII, user hijacking, IIS ARR demo) - http://omergil.blogspot.com/2017/02/web-cache-deception-attack.html
- 03 PayloadPlayground WCD guide (path confusion, delimiters, static-extension/dir, safe 2-account confirmation) - https://payloadplayground.com/blog/web-cache-deception-guide
- 04 Doyhenard "Gotta cache 'em all" (DEF CON 32: URL discrepancies, arbitrary WCD + arbitrary cache poisoning, Cache-What-Where) - https://portswigger.net/research/gotta-cache-em-all
- 05 PayloadsAllTheThings WCD (payload formats, Cloudflare cached extensions + Cache Deception Armor bypasses, OpenAI ATO) - https://swisskyrepo.github.io/PayloadsAllTheThings/Web%20Cache%20Deception/
- 06 Rahul M S REAL PortSwigger lab walkthrough (exploiting path delimiters `;`, exploit-server deliver; eval map) - https://1amrahul.medium.com/web-cache-deception-exploiting-path-delimiters-for-walkthrough-practitioner-0d69b3eb5ce4 (isAccessibleForFree)

## Distinct techniques
cache-key vs routing-rule discrepancy; static-extension rule abuse (append .css/.js to a dynamic route); static-directory rule abuse (/static/..%2f..%2faccount); path-mapping discrepancy (framework ignores trailing segment); DELIMITER discrepancies (`;` matrix params Tomcat, `?`, `#`/%23, %0a/%0d, %00, `\`/%5c; raw + percent-encoded); delimiter-DECODING discrepancies (origin decodes before parsing, cache doesn't); NORMALIZATION discrepancies (origin resolves ..%2f traversal, cache doesn't, and vice versa); cache-buster hygiene; detecting cached responses (X-Cache/cf-cache-status/Age); 2-account safe confirmation; Cloudflare extension list + Cache Deception Armor + .avif bypass; arbitrary WCD + arbitrary cache poisoning (Doyhenard Cache-What-Where). Real: PayPal $3k, OpenAI/ChatGPT JWT ATO (Nagli/Shockwave), undisclosed session/security-answer hijacks.

## Not used (coverage saturated)
- arxiv "Cached and Confused" (academic survey; path-confusion variants covered by 03/04), usenix "WCD Escalates!", cloudflare blog (defense covered), hbenja47/varutra/unboundcompute explainers, scribd/BlackHat PDF (= Omer Gil wp). Cross-ref existing web-cache-poisoning skill (the twin).

## Paywalled / skipped
- None used were paywalled (lab walkthrough isAccessibleForFree). No hard paywall this run.
