# Extracted: PortSwigger file upload
Source: 01-portswigger-file-upload.md | https://portswigger.net/web-security/file-upload

- Vuln type / sub-variant: full taxonomy - web-shell RCE, content-type bypass, prevent-exec->path-traversal, extension blacklist bypass + .htaccess/web.config, obfuscated extension, polyglot, race condition, PUT, client-side scripts (SVG/HTML XSS), parser (XXE).
- Target type: any upload (image/avatar/resume) on a server that executes uploaded scripts or serves them same-origin.
- Recon signal: upload accepts a server-side script; the `Content-Type` RESPONSE header reflects the ext->MIME mapping (tells you if the server would execute it).
- Root cause: insufficient validation of name/type/contents/size + server configured to execute the uploaded type (or serve it same-origin).
- Exploitation steps: web shell `<?php echo system($_GET['command']); ?>` -> `GET /x.php?command=id`; content-type spoof (keep .php, set Content-Type image/jpeg); path traversal in `filename` (`../`) to an executable dir; .htaccess `AddType application/x-httpd-php .l33t`; obfuscate ext (pHp, .php.jpg, .php., %00, multibyte, non-recursive strip exploit.p.phphp); polyglot (ExifTool PHP in JPEG metadata); race (request during the AV-scan validate-then-delete window); PUT /x.php.
- Bypasses: case/double-ext/trailing-char/url-encode/null-byte/multibyte/strip-exploit.
- Impact: RCE (web shell), overwrite, DoS, source leak, stored XSS (same-origin SVG/HTML), XXE.
- Bounty: n/a (reference, 7 labs incl. EXPERT race).
- Lesson: match the bypass to the failed validation (content-type=spoof header, blacklist=alt ext / config upload, content-check=polyglot). Upload dir may be non-exec but traversal reaches an exec dir. SVG/HTML XSS needs same-origin. Prevent: allowlist ext + no `../` + rename + validate before permanent store + framework.
