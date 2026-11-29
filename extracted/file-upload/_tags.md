# File upload extracted notes - tag index

## By impact
- RCE (web shell, stack executes upload): 01, 02, 04, 05, 07, 11, 13
- stored XSS (SVG/HTML same-origin): 01, 03, 08
- SSRF (SVG/HTML): 03
- XXE (SVG/office/XML): 01, 03, 11 (cross-ref xxe skill)
- path traversal (filename `../`): 01, 08
- overwrite / DoS: 01
- source disclosure (serve-as-text / path leak): 01, 11, 13

## By validation layer bypassed
- client-side only: 03, 07
- Content-Type / MIME spoof (client-controlled): 01, 02, 03, 04, 06, 08, 09, 13
- extension blacklist: 01, 02, 04, 05, 07 (case, alt .phtml/.php5/.pht/.phar/.shtml/.inc, double-ext, reverse-ext .php.jpg, trailing dot/space, NTFS ::$DATA, null-byte, multibyte unicode, nth-ext, non-recursive-strip)
- extension whitelist (loose regex): 01, 02
- magic bytes / signature: 02, 04, 05, 08, 09 (prepend GIF89a/FFD8FF/89504E47/%PDF/PK)
- polyglot (valid image + executes): 01, 05, 08
- content scanner (obfuscated PHP): 05, 13
- serve-side config upload (.htaccess AddType/AddHandler, web.config): 01, 07
- race condition (validate-then-delete window): 01
- PUT method: 01

## Windows-specific: trailing-space/dot strip 04, 11; NTFS ::$DATA 05

## Real-world disclosed
- 11 Starbucks #506646 (trailing-space .asp webshell, Critical 10.0)
- 13 Clear Gate (image.png.php + WAF exec-function bypass, WordPress RCE)

## Prevention: 06 (OWASP), 09 (Vaadata), 08 (parser validation), 01 (allowlist/rename/off-webroot)

## Tools: Fuxploider, Upload Scanner, file-upload-traverser (03); Upload_Bypass (13); Burp Intruder/Nuclei (05); ExifTool polyglot (01)

## CVE/report corpus: Starbucks #506646, CVE-2026-49972 (Laravel-Mediable double-ext RCE); ImageTragick/Ghostscript server-side processing (cross-ref os-command-injection #16 + xxe)
