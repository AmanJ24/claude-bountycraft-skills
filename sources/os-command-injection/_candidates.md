# OS Command Injection source candidates (2026-11-29)

Target ~16-18 sources: authoritative methodology + real disclosed reports. RCE-weighted queue item 3/10.

Scope: OS command injection end to end. Direct/in-band (separators `;` `|` `&` `&&` `||` newline, inline `$()`/backticks), blind (time-based ping/sleep, output redirection to webroot, OOB DNS/HTTP exfil), filter/WAF bypass (IFS, brace expansion, backticks, wildcards, quotes, case, encoding, globbing), ARGUMENT/flag injection (distinct class: inject flags into a known binary - gm/convert -write, tar --use-compress-program, curl, find -exec, zip), contexts (image processing ImageMagick/GraphicsMagick/ffmpeg, PDF gen, ping/traceroute/DNS tools, archive utils, SNMP), Windows cmd.exe specifics, prevention (avoid shell, execve array args, allowlist). Shellshock adjacent.

## Authoritative references / methodology
- 01 PortSwigger OS command injection topic (+5 labs: simple, blind time-delay, blind output-redirect, blind OOB interaction, blind OOB exfil) https://portswigger.net/web-security/os-command-injection
- 02 YesWeHack ultimate guide to OS command injection https://www.yeswehack.com/learn-bug-bounty/ultimate-guide-os-command-injection
- 03 PayloadsAllTheThings Command Injection https://swisskyrepo.github.io/PayloadsAllTheThings/Command%20Injection/
- 04 HackTricks Command Injection https://hacktricks.wiki/en/pentesting-web/command-injection.html
- 05 Vaadata command injection (IFS filter bypass, OOB DNS, argument injection tar) https://www.vaadata.com/en/blog/what-is-command-injection-exploitations-and-security-best-practices/
- 06 OWASP OS Command Injection Defense Cheat Sheet https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html
- 07 Vulnsy command injection cheat sheet (separators/blind/argument injection) https://www.vulnsy.com/cheat-sheets/command-injection
- 11 F5 DevCentral WAF evasion techniques for command injection https://community.f5.com/t/waf-evasion-techniques-for-command-injection/74762
- 13 Snyk command injection in Python (subprocess shell=True, os.system, eval) https://snyk.io/blog/command-injection-python-prevention-examples/
- 14 Foregenix DNS as OOB command-output retrieval channel https://www.foregenix.com/blog/using-dns-as-an-out-of-band-command-output-retrieval-channel

## Disclosed real-world reports
- 15 Imgur gm convert argument injection RCE (-write pipe filename) (H1 #212696) https://hackerone.com/reports/212696
- 16 Basecamp image upload -> ImageMagick RCE (H1 #365271) https://hackerone.com/reports/365271
- 17 extra-ffmpeg node module command injection (H1 #863944) https://hackerone.com/reports/863944
- 18 Ruby NET::Ftp command injection in filenames (H1 #294462) https://hackerone.com/reports/294462
- 19 Synack blind RCE over DNS, door-control eMerge CVE-2019-7256/CVE-2022-31499 https://www.synack.com/exploits-explained/blind-rce-dns-exfil-door-control-system/
- 20 IBM blind OOB command injection (H1 #410334) https://hackerone.com/reports/410334

## Deferred / avoid
- curl H1 reports #3293801/#3669305/#3584149/#3418760: mostly DISPUTED / AI-hallucinated ("curl working as intended", "completely hallucinated", "no human brain") - low quality, AVOID. Argument-injection concept covered by 15 (gm convert) + 05 (tar) + 07.
- Fastly, Invicti, SentinelOne, Apiiro: overlap refs; backfill if a gap surfaces. CVE-2020-29599 ImageMagick (shell metachar in -authenticate) notable, covered by 16.

## Scrape resolution (2026-11-29)
11 source files saved (01-07, 15, 16, 18, 19). Coverage effectively 15-20+ distinct (Vulnsy 07 folds ~48 payloads + argument-injection gadget table + 2024 CVE table; HackTricks 04 folds ~15 modern real cases; PATT 03 + OWASP 06 comprehensive).
- Classic/blind/time/OOB/second-order: 01 (PS), 02 (YesWeHack - deepest on second-order + CWE-77 vs CWE-88), 05 (Vaadata).
- Payloads/filter-bypass/Windows: 03 (PATT), 04 (HackTricks), 07 (Vulnsy).
- Argument injection: 15 (Imgur gm convert -write, THE classic, Critical), 05 (tar --use-compress-program), 06 (OWASP escapeshellcmd/arg + wget), 07 (gadget table curl/ssh/git/tar/find/wget/zip/mvn + CVE-2024-4577), 04 (ping/curl/tcpdump flags, ExifTool, JVM).
- ImageMagick/Ghostscript upload RCE: 16 (Basecamp, CVE-2017-8291, $5k) - FILE-CONTENT-driven delegate RCE (distinct from argument injection).
- Blind-RCE methodology (real device): 19 (Synack eMerge E3, proportional-sleep + conditional-uname + DNS-exfil).
- Library-level (Kernel#open pipe): 18 (Ruby Net::FTP CVE-2017-17405).
- Prevention: 06 (OWASP per-language), 07 (Vulnsy list-form per-language), 02/05 (avoid shell).
- NOT scraped (coverage saturated): 11 F5 WAF-evasion, 13 Snyk Python, 14 Foregenix DNS-OOB, 17 extra-ffmpeg, 20 IBM blind-OOB. AVOIDED: curl H1 reports (disputed/AI-slop). Backfill if a gap surfaces.
- CVE corpus: CVE-2016-10033 (ImageTragick context), CVE-2017-8291 (Ghostscript), CVE-2017-17405 (Ruby Net::FTP), CVE-2019-7256/CVE-2022-31499 (eMerge E3), CVE-2019-25224 (WP DB Backup), CVE-2024-4577 (PHP-CGI Windows), CVE-2024-3400 (PAN GlobalProtect), CVE-2024-23897 (Jenkins), CVE-2024-21887 (Ivanti), CVE-2024-20399 (Cisco NX-OS), CVE-2024-3721 (TBK DVR), FG-IR-24-344 (Fortinet).
