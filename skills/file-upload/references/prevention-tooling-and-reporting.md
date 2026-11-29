# Prevention, tooling, and reporting

Distilled from notes 01, 06, 08, 09, 11, 13. Paraphrased.

## Prevention (the robust combination - attacker value: what defeats you)
No single check is enough (extension bypass / Content-Type spoof / magic-byte polyglot each defeat one layer). Use ALL of:
- **Allowlist extensions** (not blacklist) - list the few permitted; reject everything else.
- **Ignore the client Content-Type** - validate type server-side, ideally by RE-ENCODING through the real parser (decode the image and re-save) which strips polyglot payloads. Magic-byte check alone is polyglot-bypassable.
- **Rename** to a random filename + append the validated extension; strip any `../` / path separators; bound length/charset.
- **Store off-webroot** or on a separate domain/CDN configured with NO execution; serve via a handler that sets a safe `Content-Type` + `Content-Disposition: attachment` for downloads; sandbox SVG/HTML (or rasterize).
- **Disable execution + config override** in upload dirs (no PHP/ASP handler; deny `.htaccess`/`web.config`).
- **Size limits** (anti-DoS); **AV / CDR** (Content Disarm & Reconstruction) scan.
- Do NOT return the full upload path in the response (Clear Gate note 13 - path disclosure is the RCE enabler).
- Use an established framework's upload handling rather than custom code (avoids race conditions).

## Tooling
- Discovery/bypass: **Upload_Bypass** (automates bypass discovery, note 13), **Fuxploider** (almandin), Burp **Upload Scanner**, **file-upload-traverser**, Nuclei `file/` templates, Burp Intruder (extension wordlist on `filename`).
- Payloads: **ExifTool** (polyglot - embed PHP in image metadata).

## CVE / report corpus
- Starbucks ecjobs #506646 (trailing-space `.asp` webshell, Critical 10.0; + removable type param -> XXE).
- Clear Gate WordPress `image.png.php` + WAF exec-function rotation -> RCE.
- CVE-2026-49972 (Laravel-Mediable < 7.0.0 double-extension `shell.php.jpg` RCE).
- Server-side processing: ImageTragick CVE-2016-3714, Ghostscript CVE-2017-8291 (os-command-injection #16 Basecamp).

## Reporting
1. **Bypass + landing context + proof:** which check you defeated (extension/content-type/magic-byte/config), the exact multipart request, the stored URL, and evidence it executes (`<?php echo 123; ?>` -> `123`) or serves same-origin (`alert(document.domain)` of your own marker).
2. **Minimal safe PoC:** a benign `echo`/`id`, or an SVG that alerts a unique marker - NOT a reverse shell, data theft, or defacement. State the escalation (RCE as which user, what it reaches) without exercising it. Delete the test file.
3. **Reproduction detail:** stack (PHP/ASP/JSP, Apache/IIS, Windows/Linux), the bypass, whether a config upload / traversal / Windows quirk was needed.
4. **Fix:** the robust combination above (allowlist + ignore client Content-Type + parser re-encode + random filename + off-webroot no-exec + deny config override).

## Disclosure note
A working web-shell upload is RCE on production. Stay in an authorized, in-scope program; use the smallest proof (echo/id or benign alert); never pivot, read real data, deface, or leave a persistent shell outside an explicit engagement; delete test uploads and request the host remove any temp files (as in the Starbucks report). See `../../CLAUDE.md`.
