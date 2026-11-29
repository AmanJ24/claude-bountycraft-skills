---
name: file-upload
description: Use when an application lets users upload files - an avatar/profile image, a resume/CV, a document or attachment, an import, or a URL-based "fetch this file" feature. Covers achieving RCE via a web shell where the server executes uploaded content, and the non-RCE impacts (stored XSS via same-origin SVG/HTML, XXE/SSRF via SVG and office/XML parsers, path traversal via the filename, overwrite, DoS). Covers bypassing each validation layer - client-side only, Content-Type/MIME spoofing (it's client-controlled), extension blacklists (case, .phtml/.php5/.pht/.phar/.shtml, trailing dot/space, NTFS ::$DATA, double and reverse-double extensions, null byte, multibyte unicode, non-recursive strip), extension allowlists (loose regex), and magic-byte/file-signature checks (polyglots, obfuscated payloads) - plus serving the file into an executable context (.htaccess/web.config config upload, path traversal to an executable directory, Apache AddHandler, PUT method), race conditions, and server-side processing sinks (ImageMagick/Ghostscript/LibreOffice). Research/methodology only: it does not send requests to live targets.
---

# File Upload Vulnerabilities

Synthesized from ~15 writeups and references (the PortSwigger file-upload topic and its 7 labs, the Intigriti and YesWeHack guides, PayloadsAllTheThings, Hackviser, the OWASP cheat sheet, Acunetix, Vaadata, and disclosed findings: the Starbucks ecjobs trailing-space `.asp` webshell (Critical 10.0) and Clear Gate's WordPress `image.png.php` RCE). Every pattern traces to `sources.md`. The headline impact is RCE via a web shell, but SVG/HTML XSS, XXE, and SSRF are common when RCE is blocked.

**The one idea:** an upload is dangerous when the server either **executes** the uploaded file (RCE via a web shell) or **serves** it in a context where its content runs (stored XSS from a same-origin SVG/HTML, XXE/SSRF from a parsed SVG/office file). Exploitation is two halves: **(1) get a malicious file past validation**, and **(2) make it land somewhere it executes or is served dangerously**. Validation almost always checks exactly one manipulable property - the *extension*, the *Content-Type header* (which the client sends), or the *magic bytes* - and each is individually bypassable; a probe of a random extension tells you blacklist vs allowlist, and the response's `Content-Type` and any disclosed path tell you whether the file would execute. Half two is about where the file lands: the upload directory may be non-executable, so you traverse the `filename` to an executable directory, upload an `.htaccess`/`web.config` to make a benign extension executable, or exploit a parse discrepancy so a `.jpg`-looking name is run as `.php`.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. A working web-shell upload is RCE - the highest-impact web bug. Prove it with the smallest safe payload (`<?php echo 123; ?>` or an `id`/`whoami` on a sanctioned host, a benign SVG that `alert`s your own marker), never a reverse shell, data exfiltration, defacement, or persistence outside an explicit engagement (see `../../CLAUDE.md`). Delete any uploaded test file afterward.

**Scope boundary:** this skill is the upload itself and getting the file executed/served. The **web shell's own payload** (command obfuscation, WAF function rotation) is the `os-command-injection` skill. **XXE via an uploaded SVG/DOCX** is detailed in the `xxe` skill (here it's one of the non-RCE impacts). **Stored XSS** mechanics are the `xss` skill; **path traversal** beyond the filename is a future skill; **ImageMagick/Ghostscript RCE** from a processed image is `os-command-injection` (ImageTragick). **SSRF via a URL-fetch upload** is the `ssrf` skill.

## 1. Recognize it

A file upload is any feature that takes a file (or a URL to fetch) and stores/processes it. The tells: an `<input type="file">`, a multipart `POST`, an avatar/resume/attachment/import feature, or a "fetch from URL" option. Dangerous when the stored file is reachable by HTTP and either executed or served with an active content-type.

Recon (notes 01, 02, 13):
- **Upload a benign file of the expected type** (a real PNG). Note the response: does it disclose the **stored path / filename convention** (the enabler for requesting a shell later)? Does the `Content-Type` of the served file reflect an executable mapping?
- **Probe a random extension** - accepted => blacklist (bypass with alt extensions); rejected => allowlist (need a regex/parse flaw or content-type/magic-byte angle).
- **Identify the validation layer**: does changing only the `Content-Type` header get it through? only the extension? does it need valid magic bytes? That decides the bypass.
- **Find where it lands**: the stored URL, whether that directory executes scripts, whether a `filename` with `../` moves it.

## 2. Where it hides

Any feature that accepts a file. Full catalog in `references/recognizing-and-impact.md`.
- **Avatar / profile image** upload (image processors -> also ImageMagick/XXE).
- **Resume / CV / document / attachment** upload (office/XML -> XXE; the classic RCE surface on HR/job portals, note 11).
- **Import** features (CSV/XML/JSON/office).
- **Rich-text / WYSIWYG image upload**, comment attachments.
- **URL-based "fetch this file"** (server downloads to a temp dir -> race conditions, SSRF).
- **PUT / WebDAV** endpoints (probe with `OPTIONS`).

## 3. Test methodology

Recon -> bypass validation -> ensure execution/serving -> prove safely.

1. **Recon** (§1): benign upload (path + content-type + convention), random-extension probe (blacklist vs allowlist), identify the checked property, find the landing directory.
2. **Get past validation** (notes 02, 04, 05): target the specific check - Content-Type spoof (`filename=x.php`, `Content-Type: image/png`); extension blacklist (`.phtml`/`.php5`/`.pht`/`.phar`, case, `shell.php.jpg`, `shell.php%00.jpg`, trailing `shell.php.`/`shell.asp `, non-recursive strip `exploit.p.phphp`); whitelist (loose regex `shell.jpg.php`); magic bytes (prepend `GIF89a`/`FFD8FF`/`\x89PNG` to the payload); polyglot (ExifTool PHP-in-JPEG, or `GIF89a...__halt_compiler();`); content scanner (obfuscated PHP - cross-ref os-command-injection). See `references/extension-and-content-bypass.md`.
3. **Ensure it executes / serves dangerously** (notes 01, 07, 11): upload `.htaccess` (`AddType application/x-httpd-php .l33t`) or `web.config` to map a benign extension to execute; traverse the `filename` (`../`) to an executable directory; exploit Apache `AddHandler` (any name containing `.php` runs); Windows trailing-space/dot strip; `PUT /x.php`; race condition (request during the validate-then-delete window). See `references/serve-side-and-advanced.md`.
4. **If RCE is blocked, pivot** (note 03): same-origin SVG/HTML stored XSS; SVG XXE (file read/SSRF); SSRF via SVG/HTML; filename injection; server-side processing RCE (ImageMagick/Ghostscript). See `references/non-rce-svg-xxe-ssrf.md`.
5. **Prove safely**: `<?php echo 123; ?>` then GET it; a benign `id`/`whoami` or an SVG `alert` of your own marker. Record the stored URL. Delete the test file.

## 4. Known bypass / evasion patterns

Summary; full lists in the references.
- **Content-Type is client-controlled** - always try spoofing it to an allowed MIME (`image/png`/`image/jpeg`/`image/gif`) regardless of extension.
- **Blacklist** -> alt executable extensions, case, double/reverse-double extension, trailing dot/space (Windows), `%00`/`;` (C-vs-high-level filename discrepancy), NTFS `::$DATA`, multibyte unicode, non-recursive strip.
- **Allowlist** -> loose regex (`\.jpg` anywhere) lets `shell.php.jpg`/`shell.jpg.php` through; parse discrepancy between the validator and the server.
- **Magic-byte check** -> prepend the real signature; polyglot that's a valid image AND executes.
- **Content scanner** -> obfuscate the PHP (short tags, concat, hex, base64, `assert`); rotate the exec function if a WAF blocks `system` (try `exec`/`passthru`/`shell_exec`/backticks - note 13).
- **Non-executable upload dir** -> `.htaccess`/`web.config` upload, traversal to an exec dir, or Apache `AddHandler` misconfig.
- **URL-fetch race** -> brute-force a `uniqid()` temp name; extend the window with a large padded file.

## 5. Common false positives

- **"Uploaded successfully" != exploitable** - you must be able to REQUEST the file AND it must execute or serve with an active content-type. A file stored off-webroot, on a no-exec CDN, or served as `text/plain`/`attachment` is often inert (may still leak source or allow XXE).
- **SVG/HTML XSS only fires same-origin** - if the upload is served from a separate sandbox domain or with `Content-Type: text/plain`/`Content-Disposition: attachment`, the script won't run in the app origin.
- **A polyglot that doesn't execute** - if the server re-encodes the image through its parser, the embedded payload is stripped; magic bytes alone passing validation doesn't mean the body runs.
- **Extension accepted but not executed** - the server may store `shell.php` but never map that directory/extension to the PHP handler; confirm execution, don't assume.
- **Client-side-only block** - a browser-side check is not a vuln by itself; confirm the server accepts the direct POST.

## 6. Reporting

Lead with proven impact, smallest safe PoC first. Full guidance in `references/prevention-tooling-and-reporting.md`.
- Show the **validation bypassed + landing context**: which check you defeated (extension/content-type/magic-byte/config), the exact multipart request, the stored URL, and that requesting it executes (`echo 123` -> `123`) or serves the script same-origin.
- Prove with the least-damaging payload: a benign `echo`/`id`, or an SVG that `alert`s a unique marker - never a reverse shell, data theft, or defacement. State the escalation (RCE as which user, what it reaches) without exercising it. Delete the test file.
- Name the stack (PHP/ASP/JSP, Apache/IIS, Windows/Linux), the bypass, and whether a config upload or traversal was needed, so triage can reproduce.
- Give the precise fix: **allowlist** extensions; **ignore the client Content-Type** and validate content server-side (re-encode via the real parser); **rename** to a random filename and strip `../`; **store off-webroot or on a no-exec origin**; disable `.htaccess`/`web.config` override and script execution in upload dirs; size limits; scan/CDR.

## 7. Sources

See `sources.md` for the full list (~15 writeups/references, with the extracted-note links).
