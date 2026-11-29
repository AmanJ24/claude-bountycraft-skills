# OWASP - File Upload Cheat Sheet
Source: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
Scraped: 2026-11-29 (from search excerpt + OWASP guidance)

## Extension-validation pitfalls (bypasses to defend against)
- Double extensions: `.jpg.php` circumvents a naive regex like `\.jpg`.
- Null bytes: `.php%00.jpg` - `.jpg` truncated, `.php` becomes the effective extension.
- Case manipulation: `.pHp`, `.phP` bypass case-sensitive blocklists.

## File Upload protection (defense checklist)
- **Extension allowlist** (not blocklist) - list the FEW permitted extensions; reject everything else.
- **Filename sanitization** - generate a new random filename; strip path/traversal (`../`); limit length and charset.
- **Content-Type** - do NOT trust the client-supplied Content-Type; validate server-side.
- **Content validation** - verify the file is actually the declared type (parse/re-encode via the real library, not just magic-byte check); for images, re-encode to strip embedded payloads.
- **Storage** - store uploads OUTSIDE the webroot, or on a separate domain/CDN configured with NO execution; serve via a handler that sets a safe Content-Type and `Content-Disposition: attachment` where appropriate.
- **Execution prevention** - ensure the upload directory cannot execute scripts (no PHP/ASP handler); disable `.htaccess`/`web.config` override in upload dirs.
- **Size limits** - enforce max size (prevent DoS/disk fill).
- **Antivirus / CDR** - scan or disarm (Content Disarm & Reconstruction) uploaded files.
- **SVG/HTML** - serve from a sandboxed origin or convert to raster; set `Content-Type` + CSP to prevent same-origin script execution.

## Key principle
Each single naive check (extension / content-type / magic bytes) is individually bypassable; use the COMBINATION: allowlist extension + ignore client content-type + parser-validate (re-encode) content + store off-webroot no-exec + random filename.
