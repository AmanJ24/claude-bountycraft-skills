# Web Cache Deception - sources

6 sources covering 15-20+ distinct techniques. Each has a structured note in
`extracted/web-cache-deception/`. Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall
bypass).

## References / methodology
1. PortSwigger Web Security Academy, Web cache deception (topic + lab ladder; Black Hat USA 2024 research). https://portswigger.net/web-security/web-cache-deception - note 01
3. PayloadPlayground, Web Cache Deception: Path Confusion, Delimiters, and Static-Extension Tricks (safe 2-account method). https://payloadplayground.com/blog/web-cache-deception-guide - note 03
5. PayloadsAllTheThings, Web Cache Deception (payloads, Cloudflare extension list + Cache Deception Armor bypasses). https://swisskyrepo.github.io/PayloadsAllTheThings/Web%20Cache%20Deception/ - note 05

## Foundational / research
2. Omer Gil, Web Cache Deception Attack (2017 foundational; PayPal $3,000 PII, user hijacking). http://omergil.blogspot.com/2017/02/web-cache-deception-attack.html - note 02
4. Martin Doyhenard, Gotta cache 'em all: bending the rules of web cache exploitation (PortSwigger Research / DEF CON 32; arbitrary WCD + arbitrary cache poisoning, Cache-What-Where). https://portswigger.net/research/gotta-cache-em-all - note 04

## Real-world lab walkthrough
6. Rahul M S, Web Cache Deception: Exploiting Path Delimiters (PortSwigger lab walkthrough, `;` delimiter; isAccessibleForFree). https://1amrahul.medium.com/web-cache-deception-exploiting-path-delimiters-for-walkthrough-practitioner-0d69b3eb5ce4 - note 06

## Referenced within the sources
- PortSwigger WCD lab delimiter list; OWASP Web Cache Deception; Kettle "Practical Web Cache Poisoning" / "Web Cache Entanglement"; OpenAI/ChatGPT account-takeover (Nagli / Shockwave 2023-2024); Cloudflare Cache Deception Armor docs; HackerOne #1391635 (.avif Armor bypass); arxiv "Cached and Confused" + usenix "WCD Escalates!" (academic surveys, not scraped).
- Cross-reference: the existing `web-cache-poisoning` skill (the twin, opposite direction) and `http-request-smuggling` (same URL-parsing discrepancies).

## Paywalled / skipped
- None used were paywalled (the lab walkthrough is isAccessibleForFree). No hard paywall this run.
