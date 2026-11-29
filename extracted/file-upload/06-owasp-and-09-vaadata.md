# Extracted: OWASP File Upload Cheat Sheet + Vaadata (prevention)
Sources: 06-owasp-file-upload-cheatsheet.md | 09-vaadata-file-upload.md

- Vuln type / sub-variant: prevention (defender view; attacker value = what's robust vs bypassable).
- Target type: any upload.
- Recon signal: for the attacker - which check is present; MIME via Content-Type header (client-controlled, spoofable) vs file-signature/magic-bytes.
- Root cause: naive single-layer validation.
- Exploitation steps (inverse): extension blacklist bypass (double-ext `.jpg.php`, null-byte `.php%00.jpg`, case `.pHp`); Content-Type spoof (client-controlled); magic-byte polyglot (prepend GIF89a/FFD8FF/89504E47).
- Bypasses: as above.
- Impact: RCE/XSS/XXE.
- Bounty: n/a (reference).
- Lesson (the robust defense = what to expect when hunting): allowlist extensions; ignore client Content-Type (validate server-side, ideally re-encode via the real library); random filename + strip `../`; store OFF the webroot or on a separate no-exec origin/CDN; disable script execution + config override (.htaccess/web.config) in upload dirs; size limits; AV/CDR; serve SVG/HTML sandboxed. Content-Type header is always client-controlled; magic bytes stronger but polyglot-bypassable; only parser re-encode + allowlist + no-exec storage is robust.
