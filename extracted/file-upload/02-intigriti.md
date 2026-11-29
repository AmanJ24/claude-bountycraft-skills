# Extracted: Intigriti advanced file upload
Source: 02-intigriti-advanced-file-upload.md | https://www.intigriti.com/researchers/blog/hacking-tools/insecure-file-uploads-...

- Vuln type / sub-variant: blacklist vs whitelist detection + content-type/magic-byte bypass.
- Target type: upload with server-side type validation.
- Recon signal: upload a RANDOM extension - accepted = blacklist (bypass with alt ext); rejected = allowlist (need regex/parse flaw or content-type/magic-byte).
- Root cause: validation of one manipulable property.
- Exploitation steps: whitelist-ext + malicious content-type (`filename="x.png"` + `Content-Type: application/x-php`); OR malicious-ext + allowed content-type (`filename="x.php"` + `Content-Type: image/png`); OR magic bytes (`\x89PNG...` prepended to the PHP payload with `filename="x.php"`).
- Bypasses: loose regex `\.jpg` matches `shell.php.jpg`/`shell.jpg.php`; combine several bypasses.
- Impact: RCE.
- Bounty: n/a (reference).
- Lesson: identify WHICH property is checked (extension / content-type / magic bytes) and target exactly that; random-extension probe distinguishes blacklist from allowlist.
