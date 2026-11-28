# Sources: XXE skill

14 source files (covering 15-20+ distinct sources) distilled into `extracted/xxe/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/xxe/`. Paraphrased, never copied; only citation lines and short payload snippets overlap source text. Several sources are meta-references that fold in many writeups (03 YesWeHack ~15 techniques, 05 PATT ~25 referenced writeups, 11 web-in-security the RUB academic taxonomy, 12 chs.us ~20 CVEs/chains).

Scope: XXE / DTD attacks end to end (classic in-band file read, SSRF incl. IMDS/localhost, blind OOB exfil via parameter entities + external DTD, error-based via remote + local-DTD reuse, XInclude, file-upload SVG/DOCX/XLSX, content-type pivot, SAML/SOAP/RSS, DoS, RCE escalation, per-parser prevention). SSRF downstream playbook cross-referenced to the `ssrf` skill; deserialization adjacent.

## References and methodology (no single finding)

| # | Title | Author / Org | URL | Role |
|---|-------|--------------|-----|------|
| 01 | XXE injection (topic + labs) | PortSwigger Web Security Academy | https://portswigger.net/web-security/xxe | spine: types, in-band file read/SSRF, XInclude, file-upload, content-type pivot |
| 02 | Finding and exploiting blind XXE | PortSwigger Web Security Academy | https://portswigger.net/web-security/xxe/blind | spine: OOB exfil, error-based, local-DTD repurposing |
| 03 | The ultimate Bug Bounty guide to exploiting XXE | Pwnii (YesWeHack) | https://www.yeswehack.com/learn-bug-bounty/xml-external-entity-guide-xxe | parsers-hide, file-upload/canarytoken, content-type, SSRF-IMDS, RCE wrappers, bypasses |
| 04 | XXE: advanced exploitation guide | blackbird-eu (Intigriti) | https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-advanced-xxe-vulnerabilities | external-DTD/param-entity filter bypass, UTF-7, expect/phar/filter, second-order |
| 05 | XML External Entity | swisskyrepo / PayloadsAllTheThings | https://swisskyrepo.github.io/PayloadsAllTheThings/XXE%20Injection/ | payload arsenal, exotic files (DOCX/XLSX/SVG/SOAP), DoS, tools, ~25 referenced writeups |
| 06 | XXE - XEE - XML External Entity | carlospolop / HackTricks | https://hacktricks.wiki/en/pentesting-web/xxe-xee-xml-external-entity.html | jar: upload-hold + file access, RSS, system-DTD |
| 07 | XML External Entity Prevention Cheat Sheet | OWASP | https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html | per-parser default-safety (Java/.NET/PHP/Python/libxml2), CWE-611, Semgrep |
| 08 | Out-of-band XML external entity (OOB XXE) | Tomasz A. Nidecki (Invicti) | https://www.invicti.com/learn/out-of-band-xml-external-entity-oob-xxe | OOB vs blind, external-DTD exfil mechanics |
| 11 | DTD Cheat Sheet | Spaeth, Mainka, Mladenov (RUB / web-in-security) | https://web-in-security.blogspot.com/2016/03/xxe-cheat-sheet.html | authoritative taxonomy: DoS/classic/evolved/OOB/SSRF/schema/XInclude/XSLT, CDATA-wrap, attribute-value, netdoc |
| 12 | XXE Injection: Payloads, Exploitation & Defense | chs.us | https://chs.us/guides/xxe/ | ~20-CVE corpus, entity rules, Honoki/Bugcrowd chains, GeoNetwork Saxon-XSLT RCE, URI schemes |
| 13 | SVG Unveiled: Understanding XXE | Luan Pham (OPSWAT) | https://www.opswat.com/blog/svg-unveiled-understanding-xxe-vulnerabilities-and-defending-your-codebase | SVG upload XXE, CVE-2020-10799 svglib/lxml resolve_entities, dependency risk |

## Disclosed / real-world findings

| # | Title | Program | URL | Disclosed | Outcome |
|---|-------|---------|-----|-----------|---------|
| 15 | XML Parser Bug: XXE which leads to RCE | drchrono (sasi2103) | https://hackerone.com/reports/55431 | yes | C-CDA XML import "Preview" -> /etc/passwd file read; $500; "any file/command" |
| 17 | XXE with RCE potential (CVE-2017-3548) | U.S. DoD / Oracle PeopleSoft (sp1d3rs) | https://hackerone.com/reports/710654 | yes | XXE->SSRF to localhost Axis AdminService->service deploy->RCE; High |
| 19 | SSRF on SAML Application - Import via URL | Ping Identity (ziot/Brett Buerhaus) | https://hackerone.com/reports/324005 | yes | SAML metadata import-by-URL -> blind SSRF (IMDS + internal); Medium 6.1; $450 |

## CVEs referenced across sources
CVE-2017-3548 (PeopleSoft), CVE-2017-10271 (WebLogic XMLDecoder), CVE-2018-11788 (Karaf), CVE-2019-8986 (TIBCO SOAP XXE), CVE-2020-10799 (svglib/lxml), CVE-2021-33813 (JDOM), CVE-2021-34429 (Jetty XInclude), CVE-2021-3541 (libxml2 Parameter Laughs), CVE-2023-34034 / CVE-2024-22257 (Spring Security SAML), CVE-2025-27136 (LocalS3), CVE-2026-29924 (Grav SVG), CVE-2026-58400 / CVE-2026-63219 (GeoNetwork Saxon-XSLT).

## Extracted notes
Each source has a structured note in `extracted/xxe/NN-*.md` (tags + CVE index in `extracted/xxe/_tags.md`). Candidate list, filter rationale, and scrape resolution in `sources/xxe/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
09 h3xStream GoSecure local-DTD (JS-only render; covered by 02/05/11), 10 h3xStream identifying-XXE, 14 Vulnsy cheat sheet, 16 Starbucks (.aspx XXE - ASP.NET surface), 18 Informatica (ftp OOB exfil). Techniques covered by 11/12; Starbucks/Informatica would add ASP.NET + FTP-exfil real-world surfaces only.
