# decryptiondigest - Testing and Remediating File Upload Vulnerabilities
Source: https://www.decryptiondigest.com/blog/file-upload-vulnerability-testing-remediation
Scraped: 2026-11-29 (from search excerpt)

## The three naive validations and why each is bypassable
1. **Extension check** - bypassable via double extensions (`shell.php.jpg`, some servers execute the LEFTMOST executable extension), null bytes (`shell.php%00.jpg`, some truncate at the null), and alternative extensions (`.phtml`, `.php5`) not in the denylist.
2. **Content-Type header check** - the CLIENT controls it; one Burp interception changes `application/x-php` -> `image/jpeg`.
3. **Magic-bytes / file-signature check** - bypassable via POLYGLOT files: valid magic bytes for one format (JPEG `FFD8FF`, PNG `89504E47`) + executable payload in the body.

## Six systematic test scenarios
1. Double extension `shell.php.jpg`.
2. Null byte `shell.php%00.jpg`.
3. Content-type spoof (Burp: change to image/jpeg).
4. Content-validation bypass via polyglot files.
5. Path traversal via filename (`../`).
6. Server-side processing vulns (ImageMagick/Ghostscript, LibreOffice) - cross-ref os-command-injection + xxe.

## Polyglot vs parser validation (the key insight)
A polyglot is one file valid for TWO formats (valid JPEG magic bytes + PHP after the image header). It defeats magic-byte checks. The STRONGER defense is FORMAT-SPECIFIC PARSER VALIDATION: actually decode the file through the real image library (re-encode) - a polyglot must then also satisfy the parser's structural requirements, which usually strips the payload.

## SVG same-origin danger
An SVG served with `Content-Type: image/svg+xml` from the SAME ORIGIN as the app -> any embedded `<script>` runs in the app's origin (stored XSS).

## The combination that's hard to bypass
Allowlist extensions + ignore client Content-Type entirely + re-encode/parser-validate content + store off-webroot (no execution) + random filename. Each naive check alone is individually bypassable (extension bypass / header spoof / polyglot).
