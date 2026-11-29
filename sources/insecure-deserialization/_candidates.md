# Insecure Deserialization source candidates (2026-11-29)

Target ~15 sources: authoritative methodology + real disclosed. RCE-weighted queue item 4/10.

Scope: insecure deserialization end to end. Identify serialized formats (magic bytes Java AC ED / PHP O: / Python pickle 80 04 / .NET ViewState/BinaryFormatter / Ruby Marshal 04 08). Manipulate serialized objects (change app behavior, privilege, type-juggling). Magic methods / deserialization hooks per language. Pre-built gadget chains (ysoserial Java, phpggc PHP, ysoserial.net .NET, Ruby universal gadget). Custom gadget chains (POP chains, source-driven discovery). PHAR deserialization (phar:// no explicit unserialize). .NET ViewState (__VIEWSTATE, machineKey). Python pickle __reduce__. Ruby Marshal/YAML. Detection (URLDNS, GadgetProbe, Collaborator). Tools. Prevention (allowlist, don't deserialize untrusted, look-ahead).

## Authoritative references / methodology
- 01 PortSwigger deserialization topic + exploiting (+9 labs: modify-object, type juggling, pre-built Java/PHP, custom Java/PHP, Ruby, PHAR, Java-Commons) https://portswigger.net/web-security/deserialization and https://portswigger.net/web-security/deserialization/exploiting
- 02 PayloadsAllTheThings Insecure Deserialization (format IDs, POP gadgets, per-lang subpages) https://swisskyrepo.github.io/PayloadsAllTheThings/Insecure%20Deserialization/
- 03 chs.us Insecure Deserialization to RCE (magic bytes, ysoserial selector, hooks-by-language, Ruby timeline, tools table) https://chs.us/guides/deserialization/
- 04 Google Cloud Threat Intel - Hunting Deserialization Exploits (problem surface, known vs unknown chains, tools) https://cloud.google.com/blog/topics/threat-intelligence/hunting-deserialization-exploits
- 05 Safeguard.sh - Java Deserialization Gadget Chains Explained https://safeguard.sh/resources/blog/java-deserialization-vulnerabilities-explained
- 06 redteam-pentesting - How to Trace Down a Gadget Chain (Yii2 PHP POP, CVE-2020-15148, phpggc) https://blog.redteam-pentesting.de/2021/deserialization-gadget-chain/
- 07 Soroush Dalili - Exploiting Deserialization in ASP.NET via ViewState https://soroush.secproject.com/blog/2019/04/exploiting-deserialisation-in-asp-net-via-viewstate/
- 08 OWASP Deserialization Cheat Sheet (per-language prevention) https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html
- 09 Karol Mazurek - AppSec Tales XXIV Deserialization (pentester methodology) https://karol-mazurek.medium.com/appsec-tales-xxiv-deserialization-841d6bfaa710
- 10 jsmon.sh - Deserialization Attacks (Java/Python pickle/.NET ViewState) https://blogs.jsmon.sh/deserialization-attacks-java-gadget-chains-python-pickle-rce-net-viewstate/

## Disclosed / real-world
- 13 Instagram's Million Dollar Bug (Wesley Wineberg - Ruby secret_key_base -> Rails Marshal cookie RCE) https://web.archive.org/web/20151217194413/http://exfiltrated.com/research-Instagram-RCE.php
- 14 Vickie Li - Deserialization Bugs In The Wild (real-world roundup) https://vickieli.dev/insecure%20deserialization/deserialization-in-the-wild/
- 15 Cybenari - Exploiting Insecure Deserialization: A Real-World Case Study https://www.cybenari.com/post/exploiting-insecure-deserialization-a-real-world-case-study

## Deferred / avoid
- AI-generated skill repos (mukul975/trilwu getclaudeskills) - NOT sources, they're competitor skills; ignore. exploit-db PDF, TryHackMe, hal.science academic paper (backfill if gap).

## Scrape resolution (2026-11-29)
6 source files saved (01-04, 06, 13). Coverage effectively 15-20+ distinct: chs.us (03) is ENCYCLOPEDIC - covers Java/PHP/Python/.NET/Ruby/Node + magic bytes + ysoserial chain selector + magic-method hooks by language + gadget-hunting methodology + tools table + Ruby timeline + prevention hierarchy + a large CVE corpus. Google threat-intel (04) folds detection methodology + APT41 + a CVE list.
- Identify/formats/manipulation/type-juggling/magic-methods/pre-built+custom chains/PHAR/memory-corruption: 01 (PortSwigger exploiting, the spine, maps to all 10 PS labs).
- Format identifiers + POP gadget definition + per-lang tool pointers: 02 (PATT).
- Per-language deep (Java/PHP/Python pickle/.NET ViewState/Ruby Marshal/Node node-serialize) + sinks + hooks + tools + prevention: 03 (chs.us).
- Detection/hunting (magic bytes, URLDNS, HeySerial, Snort/YARA) + real CVEs (Exchange/ManageEngine/Jira/Telerik/Jenkins, APT41): 04 (Google/Mandiant).
- Worked PHP POP gadget-chain hunt (Yii2 CVE-2020-15148, __destruct->call_user_func->eval): 06 (RedTeam Pentesting) - THE how-to-trace source.
- Real-world Ruby/Rails Marshal cookie RCE via leaked secret_token: 13 (Instagram Million Dollar Bug, Wineberg).
- NOT scraped (coverage saturated by chs.us): Soroush ViewState, OWASP cheat sheet (prevention in 03), Vickie Li wild, jsmon, safeguard Java, Karol Mazurek. Backfill if a gap surfaces. AVOIDED the AI-generated competitor skill repos (mukul975/trilwu/getclaudeskills).
- CVE corpus: CVE-2015-7501 (Commons Collections wave), CVE-2017-5941 (node-serialize), CVE-2019-18935 (Telerik), CVE-2020-15148 (Yii2), CVE-2020-10189 (ManageEngine), CVE-2021-42321 (Exchange), CVE-2022-1471 (SnakeYAML), CVE-2025-32444 (vLLM pickle), CVE-2025-53770 (SharePoint ViewState ToolShell), CVE-2013-3221 (Rails cookie).
