# CORS skill - sources

7 sources (7 extracted notes in `extracted/cors/`), synthesized 2026-11-29. Paraphrased, not copied.

## Methodology / authoritative spines
1. **PortSwigger Research - James Kettle, Exploiting CORS misconfigurations for Bitcoins and bounties**
   (the foundational writeup: origin reflection as the root cause, null via sandboxed iframe, suffix/
   prefix allowlist flaws, Safari parser-breaking, insecure-protocol TLS break, intranet pivot,
   Vary:Origin + client/server cache poisoning).
   https://portswigger.net/research/exploiting-cors-misconfigurations-for-bitcoins-and-bounties
   -> `extracted/cors/01-portswigger-kettle-research.md`
2. **PortSwigger Web Security Academy - CORS topic + 3 labs** (basic origin reflection; trusted null;
   trusted insecure protocols; XSS-via-CORS-trust; intranet without credentials).
   https://portswigger.net/web-security/cors -> `02-portswigger-academy-cors.md`
3. **Intigriti (blackbird-eu) - CORS: complete guide to exploiting advanced CORS misconfiguration**
   (ACAC gate, weak-regex bypass payload list, null srcdoc PoC, whitelisted dev platforms, CORS->SSRF).
   https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-cors-misconfiguration-vulnerabilities
   -> `03-intigriti-advanced-cors.md`
4. **HackTricks - CORS Misconfigurations & Bypass** (bypass catalogue: underscore/Safari host chars,
   Private Network Access, DNS rebinding, XSSI/JSONP callback, cache poisoning, tools).
   https://hacktricks.wiki/en/pentesting-web/cors-bypass.html -> `04-hacktricks-cors-bypass.md`
5. **PayloadPlayground - CORS Misconfiguration Exploitation: Bypass Techniques & Real-World Attacks**
   (curl probes, subdomain-takeover chain, internal-network pivot code, preflight bypass,
   wildcard+credentials reflect-workaround, prevalence figures).
   https://payloadplayground.com/blog/cors-misconfiguration-exploitation-guide
   -> `06-payloadplayground-cors-exploitation.md`

## Real-world anchors
6. **HackerOne #3081691 (aziz0x48 / Hostinger)** - 1-click ATO via a trusted, third-party-hosted
   subdomain with HTML injection -> steal the auth token -> mint a JWT -> full account takeover. The
   "Exploiting XSS via CORS trust" pattern in the wild. High (7.5).
   https://hackerone.com/reports/3081691 -> `05-h1-3081691-hostinger-subdomain-token-theft.md`
7. **HackerOne #1092125 (whoisbinit / U.S. Dept of Defense)** - WordPress `/wp-json/wp/v2/users` CORS
   misconfig allowing any origin to read the user list (enumeration). Medium.
   https://hackerone.com/reports/1092125 -> `07-h1-1092125-dod-wpjson-cors.md`

## Notes on coverage
- The 3 PortSwigger labs map onto refs: basic-reflection -> origin-validation-bypasses +
  exploitation-and-impact; trusted-null -> null-and-subdomain-trust; trusted-insecure-protocol ->
  origin-validation-bypasses §protocol (MITM-gated, documented not lab-run here).
- Cross-referenced skills (own route-in handled there): `csrf` (CORS-enabled JSON CSRF with reply-read;
  CORS is not a CSRF defense), `xss` (subdomain XSS as the CORS pivot), `access-control` (server-side
  authz of the secret endpoint, token replay), `ssrf` (intranet pivot / DNS rebinding).
- Dropped for redundancy (all "reflected origin / subdomain-reflect -> sensitive info disclosure",
  covered above): H1 #426147 xAI, #430249 Ubiquiti, #426165 Zomato, #3930957 Myndr;
  PayloadsAllTheThings + verylazytech + corben.io advanced (regex-char bypasses already captured in
  the HackTricks catalogue).
