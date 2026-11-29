# Extracted: decryptiondigest testing/remediation
Source: 08-decryptiondigest-testing-remediation.md | https://www.decryptiondigest.com/blog/file-upload-vulnerability-testing-remediation

- Vuln type / sub-variant: the 3 naive validations + polyglot-vs-parser insight + 6 test scenarios.
- Target type: any upload.
- Recon signal: which of extension / content-type / magic-byte is checked.
- Root cause: each naive check individually bypassable.
- Exploitation steps: extension -> double-ext/null-byte/alt; content-type -> Burp spoof to image/jpeg; magic-byte -> polyglot (valid signature + payload in body); path traversal via filename; server-side processing (ImageMagick/LibreOffice).
- Bypasses: polyglot (one file valid for two formats).
- Impact: RCE, XSS, XXE.
- Bounty: n/a (reference).
- Lesson: the KEY defense insight - FORMAT-SPECIFIC PARSER VALIDATION (actually decode/re-encode via the real library) beats magic-byte checks because a polyglot must also satisfy the parser's structure. SVG served `image/svg+xml` same-origin = stored XSS. Robust combo = allowlist + ignore client content-type + parser re-encode + off-webroot no-exec + random filename.
