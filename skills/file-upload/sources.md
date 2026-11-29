# Sources: File Upload Vulnerabilities skill

11 source files (covering 15-20+ distinct sources/techniques) distilled into `extracted/file-upload/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/file-upload/`. Paraphrased, never copied; only citation lines and short payload snippets overlap source text.

Scope: file upload end to end - RCE via web shell (where the server executes uploaded content), stored XSS (same-origin SVG/HTML), XXE/SSRF (SVG/office/XML parsers), path traversal (filename), overwrite, DoS; validation-layer bypasses (client-side, Content-Type, extension blacklist/allowlist, magic-byte/polyglot, content scanner); getting the file executed (.htaccess/web.config, traversal, Apache AddHandler, Windows quirks, PUT, race); server-side processing. XXE detail cross-ref `xxe`; web-shell payload/obfuscation cross-ref `os-command-injection`; SVG XSS cross-ref `xss`; SSRF cross-ref `ssrf`.

## References and methodology (no single finding)

| # | Title | Author / Org | URL | Role |
|---|-------|--------------|-----|------|
| 01 | File upload vulnerabilities (topic + 7 labs) | PortSwigger Web Security Academy | https://portswigger.net/web-security/file-upload | spine: web-shell, content-type, path-traversal, blacklist+.htaccess, obfuscated-ext, polyglot, race |
| 02 | Insecure file uploads: advanced guide | blackbird-eu (Intigriti) | https://www.intigriti.com/researchers/blog/hacking-tools/insecure-file-uploads-a-complete-guide-to-finding-advanced-file-upload-vulnerabilities | blacklist-vs-whitelist detection, content-type/magic-byte bypass |
| 03 | File Upload Attacks (Part 2) | YesWeHack | https://www.yeswehack.com/learn-bug-bounty/file-upload-attacks-part-2 | SVG XSS/SSRF/XXE, filename XSS, bypass catalog, tools |
| 04 | Upload Insecure Files | swisskyrepo / PayloadsAllTheThings | https://swisskyrepo.github.io/PayloadsAllTheThings/Upload%20Insecure%20Files/ | extension list, double/reverse/null-byte, Windows fopen strip, content-types |
| 05 | File Upload Vulnerabilities Attack Guide | Hackviser | https://hackviser.com/tactics/pentesting/web/file-upload | full payloads, magic bytes, obfuscated PHP, polyglots, tools |
| 06 | File Upload Cheat Sheet | OWASP | https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html | prevention + extension/null-byte/case notes |
| 07 | File Upload Bypass: Upload Forms Threat | Acunetix | https://www.acunetix.com/websitesecurity/upload-forms-threat/ | .htaccess AddType, Apache AddHandler double-ext, index.php.123 |
| 08 | Testing and Remediating File Upload Vulnerabilities | decryptiondigest | https://www.decryptiondigest.com/blog/file-upload-vulnerability-testing-remediation | 6 scenarios, polyglot-vs-parser validation, SVG same-origin |
| 09 | File Upload Vulnerabilities and Security Best Practices | Vaadata | https://www.vaadata.com/en/blog/file-upload-vulnerabilities-and-security-best-practices/ | magic bytes GIF89a, blacklist-vs-whitelist, MIME |

## Disclosed / real-world findings

| # | Title | Target | URL | Outcome |
|---|-------|--------|-----|---------|
| 11 | Webshell via File Upload on ecjobs.starbucks.com.cn | Starbucks (johnstone) | https://hackerone.com/reports/506646 | trailing-space `.asp ` -> ASPX webshell -> RCE; Critical 10.0; + removable allow_file_type_list -> XXE |
| 13 | File Upload RCE Exploitation | WordPress complaint form (Clear Gate / Sagiv Michael) | https://www.clear-gate.com/blog/exploiting-a-file-upload-mechanism-to-gain-rce/ | `image.png.php` + content-type bypass; WAF blocks system/passthru/shell_exec, `exec` works -> RCE |

## CVE / report corpus
Starbucks #506646 (Critical 10.0), CVE-2026-49972 (Laravel-Mediable < 7.0.0 double-extension RCE), ImageTragick CVE-2016-3714 + Ghostscript CVE-2017-8291 (server-side processing, cross-ref os-command-injection #16 Basecamp).

## Extracted notes
Each source has a structured note in `extracted/file-upload/NN-*.md` (06+09 combined; tags + corpus in `extracted/file-upload/_tags.md`). Candidate list, filter rationale, scrape resolution in `sources/file-upload/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
HackTricks / 0xn3va / verylazytech cheat sheets (overlap 04/05), Laravel-Mediable advisory (folded as a CVE reference), bug-bounty-handbook ch15 (LFI->RCE). AVOIDED AI-generated skill repos, scribd, TryHackMe.
