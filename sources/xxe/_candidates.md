# XXE source candidates (2026-11-29)

Target ~18-19 sources: authoritative methodology + real disclosed reports. RCE-weighted queue item 2/10.

## Authoritative references / methodology
- 01 PortSwigger XXE topic (+ labs: file retrieval, SSRF, file upload SVG, XInclude, modify content-type) https://portswigger.net/web-security/xxe
- 02 PortSwigger blind XXE (OOB exfil, error-based, repurpose local DTD) https://portswigger.net/web-security/xxe/blind
- 03 YesWeHack ultimate XXE bug bounty guide https://www.yeswehack.com/learn-bug-bounty/xml-external-entity-guide-xxe
- 04 Intigriti advanced XXE exploitation guide https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-advanced-xxe-vulnerabilities
- 05 PayloadsAllTheThings XXE Injection https://swisskyrepo.github.io/PayloadsAllTheThings/XXE%20Injection/
- 06 HackTricks XXE https://hacktricks.wiki/en/pentesting-web/xxe-xee-xml-external-entity.html
- 07 OWASP XXE Prevention Cheat Sheet https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html
- 08 Invicti Out-of-Band XXE https://www.invicti.com/learn/out-of-band-xml-external-entity-oob-xxe
- 09 h3xStream/GoSecure automating local DTD discovery http://blog.h3xstream.com/2019/07/automating-local-dtd-discovery-for-xxe.html
- 10 h3xStream identifying XXE (Java, gopher, jar protocol, DoS detection) http://blog.h3xstream.com/2014/06/identifying-xml-external-entity.html
- 11 web-in-security (RUB) DTD cheat sheet https://web-in-security.blogspot.com/2016/03/xxe-cheat-sheet.html
- 12 chs.us XXE guide (real CVE chains: FreeFlow Core, GeoNetwork, LocalS3) https://chs.us/guides/xxe/
- 13 OPSWAT SVG XXE deep dive https://www.opswat.com/blog/svg-unveiled-understanding-xxe-vulnerabilities-and-defending-your-codebase
- 14 Vulnsy XXE cheat sheet (classic/blind/error/SAML/content-type/DoS) https://www.vulnsy.com/cheat-sheets/xxe

## Disclosed real-world reports (HackerOne)
- 15 drchrono XXE -> RCE (H1 #55431) https://hackerone.com/reports/55431
- 16 Starbucks XXE on .aspx (H1 #500515) https://hackerone.com/reports/500515
- 17 DoD Oracle PeopleSoft XXE/RCE CVE-2017-3548 (H1 #710654) https://hackerone.com/reports/710654
- 18 Informatica marketplace OOB XXE via ftp exfil (H1 #106797) https://hackerone.com/reports/106797
- 19 Ping Identity SAML app import SSRF/XXE (H1 #324005) https://hackerone.com/reports/324005

## Deferred / backfill if gap
- Synack deep dive (two real-world cases); Imperva/Invicti classic refs (overlap with 01/08); Safeguard.sh CVE-2023-27554 Java; Horizon3 FreeFlow Core full chain (covered by 12).

## Scrape resolution (2026-11-29)
14 source files saved (01-08, 11-13, 15, 17, 19). Coverage effectively 15-20+ distinct sources (03 YesWeHack folds ~15 techniques; 05 PATT references ~25 writeups; 11 web-in-security is the RUB academic taxonomy; 12 chs.us folds ~20 CVEs/chains).
- 09 h3xStream local-DTD: page rendered as a JS-only Twitter widget (no body via scraper); its local-DTD content is covered by 02/03/05/11 (all cite GoSecure). Dropped as standalone.
- 10 h3xStream identifying-XXE, 14 Vulnsy, 16 Starbucks, 18 Informatica: NOT scraped (coverage saturated). Backfill if a gap surfaces. Starbucks(.aspx)/Informatica(ftp-exfil) would add ASP.NET + FTP-exfil real-world surfaces; web-in-security(11)+chs.us(12) already cover both techniques.
- Real-world disclosed H1 reports captured: 15 drchrono (C-CDA import -> file read, "XXE->RCE"), 17 DoD PeopleSoft (CVE-2017-3548, XXE->SSRF localhost->Axis deploy->RCE), 19 Ping Identity (SAML metadata import -> SSRF).
- CVE corpus (from 12 + 13): CVE-2017-3548 PeopleSoft, CVE-2017-10271 WebLogic, CVE-2020-10799 svglib/lxml, CVE-2021-33813 JDOM, CVE-2021-34429 Jetty, CVE-2023-34034 / CVE-2024-22257 Spring Security SAML, CVE-2025-27136 LocalS3, CVE-2026-29924 Grav, Xerox FreeFlow Core chain, GeoNetwork Saxon-XSLT chain.
