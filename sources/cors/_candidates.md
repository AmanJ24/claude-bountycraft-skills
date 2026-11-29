# CORS misconfiguration - source candidates (Find + Filter, 2026-11-29; autonomous run item 8/10)

Scope = Cross-Origin Resource Sharing misconfigurations that let a malicious origin READ a
credentialed cross-origin response (steal PII / API keys / CSRF tokens / session data -> often ATO).
Spine = James Kettle's "CORS for Bitcoins and bounties" + PortSwigger Academy CORS topic (3-4 labs).
Sub-variants:
- **Origin reflection** - `ACAO` reflects the request `Origin` + `ACAC: true` (read anything with creds).
- **`null` origin trusted** - `ACAO: null`; any site forges `null` via a sandboxed iframe (`data:`/srcdoc).
- **Weak origin allowlist / regex bypass** - suffix match (`evil-target.com`), substring/prefix
  (`target.com.evil.com`), unescaped `.` in regex, trailing-dot, arbitrary-subdomain trust.
- **Trusting all subdomains + a subdomain XSS/takeover** (or an insecure `http://` subdomain) ->
  pivot to read the credentialed API cross-origin (PortSwigger "trusted insecure protocols" lab).
- **Parser breaking** (Kettle: `Origin: http://example.com.hackxor.net` style, Safari).
- **Missing `Vary: Origin`** -> cache poisoning of the ACAO.
- **Wildcard `*`** (no creds) and `*` + creds misreading; internal-network pivot.
Impact: read session/profile/API-key endpoints cross-origin -> account takeover, PII theft.
Cross-ref: `csrf` (CORS-enabled JSON CSRF with reply-read), `xss` (subdomain XSS as the CORS pivot),
`access-control`, `ssrf` (internal pivot).

## Methodology / authoritative spines (reliably public)
1. PortSwigger Research - James Kettle, "Exploiting CORS misconfigurations for Bitcoins and bounties" (null origin, reflection, parser breaking, Vary:Origin). https://portswigger.net/research/exploiting-cors-misconfigurations-for-bitcoins-and-bounties
2. PortSwigger Web Security Academy - CORS topic + labs (basic origin reflection; trusted null origin; trusted insecure protocols subdomain). https://portswigger.net/web-security/cors
3. Intigriti - CORS: complete guide to exploiting advanced CORS misconfiguration (null, whitelisted 3rd-party origins, subdomain). https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-cors-misconfiguration-vulnerabilities
4. PayloadsAllTheThings - CORS Misconfiguration (payload/regex-bypass catalogue). https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/CORS%20Misconfiguration/README.md
5. HackTricks - CORS Misconfigurations & Bypass (regex bypasses, null, wildcard, XSSI). https://hacktricks.wiki/en/pentesting-web/cors-bypass.html
6. PayloadPlayground - CORS Misconfiguration Exploitation: Bypass Techniques & Real-World Attacks. https://payloadplayground.com/blog/cors-misconfiguration-exploitation-guide

## Real disclosed reports (impact anchors; H1 may wall)
7. H1 #426147 - X/xAI (Twitter): CORS misconfig -> Account Takeover. https://hackerone.com/reports/426147
8. H1 #430249 - Ubiquiti: CORS misconfig -> private information disclosure. https://hackerone.com/reports/430249
9. H1 #1092125 - DoD: bypassing CORS misconfig -> sensitive exposure (origin-allowlist bypass). https://hackerone.com/reports/1092125
10. H1 #3081691 - Hostinger: 1-click ATO via auth-token theft on marketing.hostinger.com (subdomain CORS). https://hackerone.com/reports/3081691
11. H1 #3930957 - Myndr: reflects any *.myndr.net origin with ACAC true -> any subdomain site reads. https://hackerone.com/reports/3930957
12. H1 #426165 - Zomato: CORS misconfig -> sensitive information disclosure. https://hackerone.com/reports/426165

## Filter decisions
- KEEP 1-6 (spines) + a subset of 7-12 (real anchors; expect some H1 walls).
- Target: scrape ~12-15 source files covering 15-20+ distinct techniques. Quality over quantity.
- Paywall/wall policy: note URL + continue if an H1 report returns the sign-in page.

## Scrape resolution (Scrape step, 2026-11-29)
7 source files saved covering 15-20+ distinct techniques:
- 01 PortSwigger Kettle research (foundational: origin reflection, null-via-sandboxed-iframe, suffix/
  prefix allowlist, parser-breaking Safari chars, insecure-protocol MITM, intranet pivot, Vary:Origin
  + client/server cache poisoning), 02 PortSwigger Academy (3 labs: basic reflection, trusted-null,
  trusted-insecure-protocol + XSS-via-CORS-trust + intranet), 03 Intigriti advanced (ACAC gate, regex
  bypass payload list, null srcdoc PoC, whitelisted dev platforms, CORS->SSRF), 04 HackTricks
  catalogue (underscore/Safari regex chars, PNA/private-network, DNS rebinding, XSSI/JSONP callback,
  cache poisoning, tools), 06 PayloadPlayground (prevalence, curl probes, subdomain-takeover chain,
  internal-network pivot code, preflight bypass, wildcard+creds nuance).
- Real anchors: 05 H1 #3081691 Hostinger 1-click ATO (trusted-subdomain XSS -> auth-token theft ->
  JWT mint), 07 H1 #1092125 DoD wp-json CORS -> user enumeration.
- NOT scraped (redundant / budget): H1 #426147 xAI, #430249 Ubiquiti, #426165 Zomato, #3930957 Myndr
  (all "reflected origin / subdomain-reflect -> sensitive info disclosure", covered by 01/06/07);
  PayloadsAllTheThings + verylazytech + corben.io advanced (regex-char bypasses already in 04).
  All in scope; dropped for quality-over-quantity (7 strong sources comprehensively cover the class).
