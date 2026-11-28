# Sources: OS Command Injection skill

11 source files (covering 15-20+ distinct sources) distilled into `extracted/os-command-injection/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/os-command-injection/`. Paraphrased, never copied; only citation lines and short payload snippets overlap source text. Several sources are meta-references that fold in many payloads/CVEs (Vulnsy ~48 payloads + argument-injection gadget table + a 2024 CVE table; HackTricks ~15 modern real cases; PayloadsAllTheThings + OWASP comprehensive).

Scope: OS command injection end to end (in-band separators + inline substitution; blind time/output-redirect/OOB-DNS-HTTP; second-order; argument injection CWE-88; image-delegate RCE; library magic-open sinks; filter/WAF bypass; Windows; prevention). Input evaluated as language code / templates is cross-referenced to the `ssti` skill; SQL/NoSQL injection are separate classes.

## References and methodology (no single finding)

| # | Title | Author / Org | URL | Role |
|---|-------|--------------|-----|------|
| 01 | OS command injection (topic + 5 labs) | PortSwigger Web Security Academy | https://portswigger.net/web-security/os-command-injection | spine: separators, blind (time/redirect/OOB), prevention |
| 02 | The ultimate Bug Bounty guide to OS command injection | Brumens (YesWeHack) | https://www.yeswehack.com/learn-bug-bounty/ultimate-guide-os-command-injection | classic/blind/OOB/time/second-order; CWE-77 vs CWE-88; escapeshellcmd-vs-arg |
| 03 | Command Injection | swisskyrepo / PayloadsAllTheThings | https://swisskyrepo.github.io/PayloadsAllTheThings/Command%20Injection/ | payload arsenal, filter bypasses, polyglot, argument injection, exfil |
| 04 | Command Injection | carlospolop / HackTricks | https://hacktricks.wiki/en/pentesting-web/command-injection.html | modern real-world: argv/option injection, ExifTool, JVM, second-order, log-poisoning, Node exec vs execFile |
| 05 | What is Command Injection? Exploitations and Best Practices | Yacine Djaber (Vaadata) | https://www.vaadata.com/en/blog/what-is-command-injection-exploitations-and-security-best-practices/ | IFS bypass, OOB DNS, tar argument injection, `--`/`./` fixes |
| 06 | OS Command Injection Defense Cheat Sheet | OWASP | https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html | per-language prevention; "every OS cmd inj is also argument injection"; escapeshellarg vs escapeshellcmd; Java exec(String) |
| 07 | OS Command Injection Cheat Sheet | Vulnsy | https://www.vulnsy.com/cheat-sheets/command-injection | ~48 payloads, Windows specifics, argument-injection gadget table, per-language defenses, 2024 CVE table |

## Disclosed / real-world findings

| # | Title | Program | URL | Disclosed | Outcome |
|---|-------|---------|-----|-----------|---------|
| 15 | RCE by command-line argument injection to `gm convert` | Imgur (neex) | https://hackerone.com/reports/212696 | yes | `gm -write |cmd` argument injection; Critical; escapeshellcmd space-not-escaped |
| 16 | Remote code execution on Basecamp.com | Basecamp (gammarex) | https://hackerone.com/reports/365271 | yes | image upload -> ImageMagick/Ghostscript delegate RCE (CVE-2017-8291); $5,000 |
| 18 | Net::FTP allows command injection in filenames | Ruby (staaldraad) | https://hackerone.com/reports/294462 | yes | `Kernel#open("|cmd")` pipe magic via server-supplied filename (CVE-2017-17405) |
| 19 | No Output, No Problem: Blind RCE Over DNS | Synack (Shea Norwood) | https://www.synack.com/exploits-explained/blind-rce-dns-exfil-door-control-system/ | yes | eMerge E3 door controller; proportional-time + conditional-uname + DNS exfil (CVE-2019-7256/CVE-2022-31499) |

## CVEs referenced across sources
CVE-2016-3714 (ImageTragick), CVE-2016-10033 (context), CVE-2017-8291 (Ghostscript), CVE-2017-17405 (Ruby Net::FTP), CVE-2019-7256 / CVE-2022-31499 (Nortek eMerge E3), CVE-2019-25224 (WordPress DB Backup), CVE-2024-4577 (PHP-CGI Windows best-fit), CVE-2024-3400 (PAN GlobalProtect), CVE-2024-23897 (Jenkins CLI), CVE-2024-21887 (Ivanti), CVE-2024-20399 (Cisco NX-OS), CVE-2024-3721 (TBK DVR), FG-IR-24-344 (Fortinet FortiOS).

## Extracted notes
Each source has a structured note in `extracted/os-command-injection/NN-*.md` (tags + CVE index in `extracted/os-command-injection/_tags.md`). Candidate list, filter rationale, and scrape resolution in `sources/os-command-injection/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
F5 DevCentral WAF-evasion, Snyk Python command injection, Foregenix DNS-OOB, extra-ffmpeg (H1 #863944), IBM blind-OOB (H1 #410334). AVOIDED: curl H1 reports #3293801/#3669305/#3584149/#3418760 (disputed / AI-hallucinated, "curl working as intended", low quality).
