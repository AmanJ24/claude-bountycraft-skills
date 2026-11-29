# File Upload Vulnerabilities source candidates (2026-11-29)

Target ~15 sources: authoritative methodology + real disclosed. RCE-weighted queue item 5/10.

Scope: file upload end to end. Impact: RCE (web shell where the stack executes uploaded content), stored XSS (SVG/HTML served same-origin), XXE/SSRF (SVG/DOCX/XML parsers), path traversal (filename `../`), DoS, client-side (filename injection), overwrite. Validation + bypass: client-side only; Content-Type/MIME spoof; extension blacklist bypass (case, .phtml/.php5/.pht/.phar/.shtml, trailing dot/space, NTFS `::$DATA`, double-ext `.php.jpg`, reverse `.jpg.php`, null byte `.php%00.jpg`, multibyte unicode, nth-extension); whitelist bypass (loose regex, content-type, magic bytes); magic-byte/polyglot (GIF89a/FFD8/89504E47 + payload, format-specific parser validation); serve-side config (.htaccess AddType/AddHandler, web.config, Apache multiple-ext). Special: PHAR/phar, log poisoning via upload, PUT method, race condition (access before validation/deletion), ImageMagick/Ghostscript/LibreOffice server-side processing (cross-ref os-command-injection + xxe). Prevention: allowlist extension + validate content (parser re-encode) + store off-webroot/separate-origin no-exec + random filename + ignore client content-type.

## Authoritative references / methodology
- 01 PortSwigger file upload topic (+7 labs: content-type bypass, prevent-exec, blacklist bypass+.htaccess, obfuscated ext null-byte, polyglot magic-byte, path traversal, race condition) https://portswigger.net/web-security/file-upload
- 02 Intigriti advanced file upload guide (whitelist/blacklist/content-type/magic-bytes) https://www.intigriti.com/researchers/blog/hacking-tools/insecure-file-uploads-a-complete-guide-to-finding-advanced-file-upload-vulnerabilities
- 03 YesWeHack File Upload Attacks Part 2 (SVG XSS/SSRF/XXE, null-byte/nth-ext/content-type/magic-byte/client/blacklist/homograph bypasses, tools) https://www.yeswehack.com/learn-bug-bounty/file-upload-attacks-part-2
- 04 PayloadsAllTheThings Upload Insecure Files (extension list, double/reverse/null-byte, Windows fopen/move_uploaded_file, content-types) https://swisskyrepo.github.io/PayloadsAllTheThings/Upload%20Insecure%20Files/
- 05 Hackviser file upload attack guide (extension/MIME/magic-byte/content-filter obfuscation, polyglots) https://hackviser.com/tactics/pentesting/web/file-upload
- 06 OWASP File Upload Cheat Sheet (prevention + extension/null-byte/case notes) https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- 07 Acunetix upload forms threat (.htaccess AddType, Apache AddHandler double-ext, index.php.123) https://www.acunetix.com/websitesecurity/upload-forms-threat/
- 08 decryptiondigest testing/remediation (6 scenarios, polyglot vs parser validation, SVG same-origin) https://www.decryptiondigest.com/blog/file-upload-vulnerability-testing-remediation
- 09 Vaadata file upload (magic bytes GIF89a, blacklist vs whitelist, MIME) https://www.vaadata.com/en/blog/file-upload-vulnerabilities-and-security-best-practices/

## Disclosed / real-world
- 11 Starbucks ecjobs webshell via file upload (trailing-space bypass -> ASPX webshell, Critical 10.0) (H1 #506646) https://hackerone.com/reports/506646
- 12 Laravel-Mediable < 7.0.0 double-extension RCE (CVE-2026-49972) https://www.vulncheck.com/advisories/laravel-mediable-file-upload-rce-via-extension-bypass
- 13 Clear Gate - Exploiting a File Upload Mechanism to Gain RCE (pentest writeup) https://www.clear-gate.com/blog/exploiting-a-file-upload-mechanism-to-gain-rce/

## Deferred / avoid
- AI-generated skill repos; TryHackMe; scribd. HackTricks/0xn3va/verylazytech cheat sheets overlap 04/05. bug-bounty-handbook ch15 (covers LFI->RCE, folded). Backfill if gap.

## Scrape resolution (2026-11-29)
11 source files saved (01-09, 11, 13). Coverage effectively 15-20+ distinct.
- Spine (all 7 PS labs + prevention): 01 PortSwigger.
- Bypass arsenal: 02 Intigriti (blacklist-vs-whitelist detection, content-type/magic-bytes), 04 PATT (extension list, double/reverse/null-byte, Windows fopen strip), 05 Hackviser (full payloads, magic bytes, obfuscated PHP, polyglots), 03 YesWeHack (SVG XSS/SSRF/XXE, null-byte/nth-ext/content-type/homograph), 07 Acunetix (.htaccess AddType/AddHandler, Apache double-ext index.php.123), 08 decryptiondigest (polyglot vs parser validation, SVG same-origin, 6 scenarios).
- Prevention: 06 OWASP cheat sheet, 09 Vaadata.
- Real-world disclosed: 11 Starbucks ecjobs (trailing-space `.asp ` -> ASPX webshell, Critical 10.0, + removable allow_file_type_list -> XXE), 13 Clear Gate (WordPress `image.png.php`+content-type, WAF blocks system/passthru/shell_exec but exec works, 3-conditions + path disclosure, Upload_Bypass tool).
- NOT scraped (coverage saturated): HackTricks/0xn3va/verylazytech (overlap 04/05), Laravel-Mediable CVE-2026-49972 (double-ext RCE, folded as a CVE reference). Backfill if gap.
- CVE/report corpus: Starbucks #506646 (Critical 10.0), CVE-2026-49972 (Laravel-Mediable double-ext RCE), ImageTragick/Ghostscript (server-side processing, cross-ref os-command-injection skill #16 Basecamp + xxe skill).
