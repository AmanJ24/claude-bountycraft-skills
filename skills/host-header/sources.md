# HTTP Host header attacks - sources

6 sources covering the full attack surface. Each has a structured note in `extracted/host-header/`.
Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## Reference / methodology
1. PortSwigger Web Security Academy, HTTP Host header attacks (topic + lab map). https://portswigger.net/web-security/host-header - note 01
2. PortSwigger Web Security Academy, How to identify and exploit HTTP Host header vulnerabilities (detection + every sink + bypasses + labs). https://portswigger.net/web-security/host-header/exploiting - note 02
3. PortSwigger Web Security Academy, Password reset poisoning. https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning - note 03

## Foundational / real-world
4. James Kettle (PortSwigger Director of Research), Practical HTTP Host Header Attacks (2013, the origin of the class; demos vs real CMSes). https://www.skeletonscribe.net/2013/05/practical-http-host-header-attacks.html - note 04
5. Vaadata, Host Header Attacks: Exploitations and Security Tips (practitioner overview + mitigations). https://www.vaadata.com/en/blog/host-header-attacks-exploitations-and-security-tips/ - note 05
6. HackTricks, Abusing Hop-by-Hop Headers (summary of Nathan Davison's research; Connection-header abuse, XFF stripping, cache-key). https://hacktricks.wiki/en/pentesting-web/abusing-hop-by-hop-headers.html - note 06

## Referenced within the sources
- PortSwigger Research, "Cracking the lens: targeting HTTP's hidden attack-surface" (James Kettle) - routing-based SSRF + malformed request line + connection-state origin.
- Nathan Davison, "Abusing HTTP hop-by-hop request headers"; RFC 9110 (Connection), RFC 9111 (caching).
- Advisories: Fabio GHSA-q7p4-7xjv-j3wf, Cloudflare Pingora GHSA-vx4q-2c55-cvmg, @fastify/reply-from GHSA-gwhp-pf74-vj37.
- Tools: Burp Proxy/Repeater/Intruder, Param Miner ("Guess headers"), Burp Collaborator.
- Cross-reference skills: `web-cache-poisoning`, `web-cache-deception`, `ssrf`, `http-request-smuggling`, `cors`, `sqli`, `ssti`, `os-command-injection`.

## Paywalled / skipped
- None. All sources are public (no paywall encountered this run).
