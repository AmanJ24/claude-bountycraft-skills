# Vaadata - File Upload Vulnerabilities and Security Best Practices
Source: https://www.vaadata.com/en/blog/file-upload-vulnerabilities-and-security-best-practices/
Scraped: 2026-11-29 (from search excerpt)

## Bypassing file extension checks
- Multiple/disguised extensions: `image.jpg.php`.
- Blacklist limits: blocking `.php` is weak (misses alt extensions). STRONGLY recommend a WHITELIST of authorized extensions (`.jpg`, `.png`, `.pdf`) so only expected types pass.

## Bypassing MIME type validation
Server-side validation is done two ways:
1. **Content-Type verification** - based on the value in the HTTP request header (CLIENT-controlled -> spoofable).
2. **File signature / magic bytes** - bytes at the start of the file typical of each format (e.g. `GIF89a` for GIF, `FFD8FF` JPEG, `89504E47` PNG). Bypass by prepending the expected signature to the malicious payload (polyglot).

## Best practices
- Whitelist extensions.
- Validate real content (not just header), ideally re-encode.
- Random filename + store off-webroot / no-exec.
- Size limits.

## Key
Content-Type header = client-controlled (spoof it). Magic-byte check = stronger than extension/MIME but still polyglot-bypassable. Only parser-level re-encoding + allowlist + no-exec storage is robust.
