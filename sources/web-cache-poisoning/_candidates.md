# Web Cache Poisoning - source candidates (Find + Filter, 2026-11-29; autonomous run item 9/10)

Scope = poisoning a shared/web cache so it stores an attacker-influenced harmful response and serves
it to other users. Spine = Kettle's "Practical Web Cache Poisoning" (2018) + "Web Cache Entanglement"
(2020) + PortSwigger Academy (~15 labs). Sub-variants:
- **Unkeyed header** reflected into the response (X-Forwarded-Host, X-Forwarded-Scheme, X-Host,
  X-Original-URL, X-Forwarded-Server) -> cached XSS / redirect / resource-import hijack.
- **Unkeyed cookie / multiple unkeyed inputs chained.**
- **Cache-key flaws:** query string excluded from the key (unkeyed query), param cloaking
  (`?param;excluded=...`, `?utm_content=x&callback=...`), fat GET (body param overriding query),
  cache-key normalization (case/encoding/path), cache-key injection (delimiter handling, Akamai).
- **Internal/chained cache poisoning**, DOM-based cache poisoning, cache-poisoned DoS (CPDoS).
- **Web Cache Deception** (related twin: trick the cache into storing a victim's authenticated page
  via path confusion `/account/wcd.css`).
Cross-ref: `xss` (the payload reflected), `access-control`/host-header attacks, `ssrf` (XFH->SSRF).

## Methodology / authoritative spines (reliably public)
1. PortSwigger Research - James Kettle, "Practical Web Cache Poisoning" (2018, foundational: X-Forwarded-Host open-graph XSS, Mozilla SHIELD, route/hidden-route poisoning, chaining unkeyed inputs). https://portswigger.net/research/practical-web-cache-poisoning
2. PortSwigger Research - James Kettle, "Web Cache Entanglement: Novel Pathways to Poisoning" (2020, advanced: unkeyed query, cache-key injection Akamai, internal cache, normalization, fat GET, param cloaking). https://portswigger.net/research/web-cache-entanglement
3. PortSwigger Web Security Academy - Web cache poisoning topic + ~15 labs (unkeyed header/cookie, multiple headers, exclude-query-from-key, param cloaking, fat GET, normalized key, cache-key injection, internal cache, DOM, chained). https://portswigger.net/web-security/web-cache-poisoning
4. Intigriti - Exploiting web cache poisoning vulnerabilities (X-Forwarded-Host, underscore->dash internal mapping cache-key bypass, regex bypass). https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-web-cache-poisoning-vulnerabilities
5. HackTricks / Mehdi0x90 - Cache Poisoning and Cache Deception. https://blog.1nf1n1ty.team/hacktricks/pentesting-web/cache-deception
6. PortSwigger Academy - Web cache deception (the twin: path-confusion to cache authenticated pages). https://portswigger.net/web-security/web-cache-deception

## Real disclosed reports (impact anchors)
7. H1 #409370 - HackerOne: DoS via cache poisoning (Kettle, $2,500; X-Forwarded-Host/Port redirect to invalid port -> CPDoS). https://hackerone.com/reports/409370
8. anasbetis023 - Don't Trust the Cache: Web Cache Poisoning and Deception writeup (real chains). https://anasbetis023.medium.com/dont-trust-the-cache-exposing-web-cache-poisoning-and-deception-vulnerabilities-3a829f221f52

## Filter decisions
- KEEP 1-7 (spines + real anchor); 8 optional. Target ~8-12 source files covering 15-20+ distinct.
- Kettle's two research papers are the must-haves (foundational + advanced).

## Scrape resolution (Scrape step, 2026-11-29)
5 source files covering 15-20+ distinct techniques:
- 01 Kettle "Practical Web Cache Poisoning" (foundational: unkeyed headers X-Forwarded-Host/X-Host/
  X-Forwarded-Scheme/X-Original-URL, methodology + Param Miner + cache-buster, basic/timed/selective/
  DOM poisoning, route + hidden-route poisoning, chaining unkeyed inputs, Drupal internal+nested cache
  CVE-2018-14773), 02 PortSwigger Academy topic (cache keys, 2 phases, impact, prevention),
  03 PortSwigger implementation-flaws = the full "Web Cache Entanglement" catalogue (unkeyed port,
  unkeyed query [PRACTITIONER lab], unkeyed param, param cloaking [Rails `;` + JSONP callback], fat GET
  + X-HTTP-Method-Override, dynamic resource import, normalized keys [URL-encode], cache-key injection
  [EXPERT], internal cache [EXPERT]; cache-oracle probing + Akamai `Pragma: akamai-x-get-cache-key`),
  04 Intigriti (X-Forwarded-Host host-header injection, underscore->dash internal-mapping cache-key
  bypass `X_Forwarded_Host`, regex bypass).
- Real anchor: 05 H1 #409370 Kettle CPDoS ($2,500; X-Forwarded-Port/Host -> dud-port redirect cached).
- NOT separately scraped: Web Cache Entanglement paper (fully captured via 03, which is derived from
  it), HackTricks cache-deception, Academy web-cache-deception (the DECEPTION twin is a distinct class;
  briefly cross-referenced, not the focus of this POISONING skill), anasbetis023 (redundant).
  Quality-over-quantity: 5 strong sources cover the design-flaw + implementation-flaw + real-impact
  space including both EXPERT lab techniques.
