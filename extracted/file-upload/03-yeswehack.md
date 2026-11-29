# Extracted: YesWeHack File Upload Attacks
Source: 03-yeswehack-file-upload-attacks.md | https://www.yeswehack.com/learn-bug-bounty/file-upload-attacks-part-2

- Vuln type / sub-variant: non-RCE impact (SVG/HTML stored XSS, SSRF, XXE) + bypass catalog.
- Target type: image/SVG/HTML upload; office/XML upload.
- Recon signal: SVG/HTML accepted and served same-origin; XML-based formats parsed.
- Root cause: content not sanitized/validated; served same-origin with an active content-type.
- Exploitation steps: SVG `<script>alert(document.domain)</script>` (same-origin only); filename XSS `filename=<script>...</script>.png`; SSRF `<iframe src="http://169.254.169.254/latest/meta-data/">`; XXE via SVG `<!DOCTYPE test [<!ENTITY xxe SYSTEM "file:///etc/hostname">]>...&xxe;`.
- Bypasses: null-byte `test.html%00`, nth-ext `test.png.html`, content-type spoof, magic byte (GIF89a prefix), client-side bypass (rename for client, intercept, rename back), blacklist (`.php3`/`.PhP`), homograph (`test.ｐhp`).
- Impact: stored XSS -> ATO, SSRF -> metadata, XXE -> file read, RCE.
- Bounty: n/a (reference).
- Lesson: don't stop at a low-impact SVG XSS - explore SSRF/XXE. SVG/HTML XSS requires same-origin serving + active content-type. Tools: Fuxploider, Upload Scanner, file-upload-traverser.
