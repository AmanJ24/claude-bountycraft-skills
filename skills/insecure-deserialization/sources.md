# Sources: Insecure Deserialization skill

6 source files (covering 15-20+ distinct sources) distilled into `extracted/insecure-deserialization/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/insecure-deserialization/`. Paraphrased, never copied; only citation lines and short payload/format snippets overlap source text. chs.us (03) is encyclopedic (Java/PHP/Python/.NET/Ruby/Node + magic bytes + ysoserial chain selector + magic-method hooks by language + gadget-hunting methodology + tools + Ruby timeline + prevention + a large CVE corpus); Google/Mandiant (04) folds detection methodology + an APT41 CVE list.

Scope: deserialization of serialized OBJECTS end to end (identify formats; tamper attributes / PHP type juggling; use-app-functionality; arbitrary object injection; magic-method hooks; pre-built + documented + custom gadget chains; PHAR; ViewState/machineKey; leaked-signing-key cookie RCE; Python pickle; Ruby Marshal; Node; detection URLDNS/JRMP/GadgetProbe; prevention). XXE is cross-referenced to the `xxe` skill; JWT/prototype-pollution/SSTI are adjacent classes.

## References and methodology (no single finding)

| # | Title | Author / Org | URL | Role |
|---|-------|--------------|-----|------|
| 01 | Exploiting insecure deserialization (+ topic, 10 labs) | PortSwigger Web Security Academy | https://portswigger.net/web-security/deserialization/exploiting | spine: identify, tamper, type-juggling, arbitrary objects, gadget chains, PHAR |
| 02 | Insecure Deserialization | swisskyrepo / PayloadsAllTheThings | https://swisskyrepo.github.io/PayloadsAllTheThings/Insecure%20Deserialization/ | magic-byte format table, POP gadget definition, per-language tool index |
| 03 | Insecure Deserialization to RCE (comprehensive guide) | chs.us | https://chs.us/guides/deserialization/ | ENCYCLOPEDIC: Java/PHP/Python/.NET/Ruby/Node, sinks, hooks-by-language, ysoserial selector, gadget-hunting, tools, prevention, CVEs |
| 04 | Now You Serial, Now You Don't: Hunting Deserialization Exploits | Alyssa Rahman (Google/Mandiant) | https://cloud.google.com/blog/topics/threat-intelligence/hunting-deserialization-exploits | 3 conditions, detection (magic bytes, URLDNS, Snort/YARA), APT41 + real CVEs |

## Disclosed / real-world findings

| # | Title | Target | URL | Outcome |
|---|-------|--------|-----|---------|
| 06 | Insecure Deserialization - How to Trace Down a Gadget Chain | Yii2 PHP framework (RedTeam Pentesting) | https://blog.redteam-pentesting.de/2021/deserialization-gadget-chain/ | worked custom PHP POP chain `__destruct`->`call_user_func`->`eval` -> RCE (CVE-2020-15148, phpggc Yii2/RCE2) |
| 13 | Instagram's Million Dollar Bug | Instagram / Rails Sensu-Admin (Wesley Wineberg) | http://exfiltrated.com/research-Instagram-RCE.php | Ruby/Rails Marshal cookie RCE via a hardcoded `secret_token` leaked in the open-source repo; cascaded to full key compromise |

## CVEs referenced across sources
CVE-2013-3221 (Rails cookie Marshal), CVE-2015-7501 (Apache Commons Collections wave), CVE-2016-9299 (Jenkins), CVE-2017-5941 (node-serialize), CVE-2019-6340 (Drupal POP), CVE-2019-18211 (C1 CMS SOAP), CVE-2019-18935 (Telerik), CVE-2020-10189 (ManageEngine), CVE-2020-15148 (Yii2), CVE-2020-36239 (Jira), CVE-2021-42321 (Exchange), CVE-2022-1471 (SnakeYAML), CVE-2025-32444 (vLLM pickle), CVE-2025-53770 (SharePoint ViewState ToolShell).

## Extracted notes
Each source has a structured note in `extracted/insecure-deserialization/NN-*.md` (tags + CVE index in `extracted/insecure-deserialization/_tags.md`). Candidate list, filter rationale, and scrape resolution in `sources/insecure-deserialization/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
Soroush Dalili ViewState deep-dive, OWASP Deserialization Cheat Sheet (prevention covered by 03), Vickie Li "Deserialization Bugs In The Wild", jsmon.sh, Safeguard.sh Java, Karol Mazurek AppSec Tales. AVOIDED the AI-generated competitor skill repos (mukul975/trilwu/getclaudeskills), exploit-db PDF, academic paper.
