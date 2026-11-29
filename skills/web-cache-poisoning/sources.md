# Web Cache Poisoning skill - sources

5 sources (5 extracted notes in `extracted/web-cache-poisoning/`), synthesized 2026-11-29.
Paraphrased, not copied.

## Methodology / authoritative spines
1. **PortSwigger Research - James Kettle, "Practical Web Cache Poisoning"** (2018, foundational: cache
   keys + unkeyed inputs, methodology + Param Miner + cache-buster, basic/timed/selective/DOM
   poisoning, Mozilla SHIELD, route + hidden-route poisoning, chaining unkeyed inputs, Drupal
   internal+nested cache CVE-2018-14773).
   https://portswigger.net/research/practical-web-cache-poisoning
   -> `extracted/web-cache-poisoning/01-portswigger-kettle-practical.md`
2. **PortSwigger Web Security Academy - Web cache poisoning topic** (cache-key fundamentals, 2-phase
   model, impact, design-flaw vs implementation-flaw split, prevention).
   https://portswigger.net/web-security/web-cache-poisoning -> `02-portswigger-academy-wcp.md`
3. **PortSwigger Academy - Exploiting cache implementation flaws** (the full "Web Cache Entanglement"
   catalogue: cache-oracle probing + Akamai key header; unkeyed port/query/param; parameter cloaking
   incl. Rails `;` + JSONP callback; fat GET + X-HTTP-Method-Override; dynamic resource import;
   normalized keys; cache-key injection [EXPERT]; internal/fragment cache [EXPERT]).
   https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws
   -> `03-portswigger-implementation-flaws.md`
4. **Intigriti - Exploiting web cache poisoning vulnerabilities** (X-Forwarded-Host host-header
   injection, underscore->dash internal-mapping cache-key bypass `X_Forwarded_Host`, regex bypass).
   https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-web-cache-poisoning-vulnerabilities
   -> `04-intigriti-wcp.md`

## Real-world anchor
5. **HackerOne #409370 (albinowax / HackerOne)** - Cache-Poisoned DoS: unkeyed X-Forwarded-Port/Host
   reflected into a redirect to a dud port, cached -> persistent DoS of all redirects. $2,500.
   https://hackerone.com/reports/409370 -> `05-h1-409370-hackerone-cpdos.md`

## Notes on coverage
- Kettle's 2020 "Web Cache Entanglement" paper is fully captured via source 03 (the Academy page
  derived from it), including both EXPERT lab techniques (cache-key injection, internal cache).
- The ~15 Academy labs map onto refs: design-flaw labs -> unkeyed-input-poisoning.md; implementation-
  flaw labs (unkeyed query/param, param cloaking, fat GET, normalized keys, cache-key injection,
  internal cache) -> cache-key-flaws.md.
- Cross-referenced skills: `xss` (the distributed payload; reflected->stored), `access-control`/
  host-header (X-Forwarded-Host also enables password-reset poisoning/routing), `ssrf` (XFH->server
  fetch). Web Cache DECEPTION is the distinct twin (cross-referenced in
  exploitation-gadgets-and-impact.md, not covered in depth).
- Dropped for redundancy/budget: standalone Web Cache Entanglement paper (captured via 03), HackTricks
  cache-deception, anasbetis023 writeup.
