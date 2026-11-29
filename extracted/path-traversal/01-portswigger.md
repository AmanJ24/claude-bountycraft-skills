# Extracted: PortSwigger path traversal
Source: 01-portswigger-path-traversal.md | https://portswigger.net/web-security/file-path-traversal

- Vuln type / sub-variant: directory traversal (arbitrary file read) + the bypass ladder.
- Target type: any file/path param reaching a filesystem read (image loader, download, template).
- Recon signal: `?filename=`/`?file=` that returns file contents; base dir + user input.
- Root cause: user input appended to a base dir and read via a filesystem API with no canonicalization.
- Exploitation steps: `filename=../../../etc/passwd` (Unix) / `..\..\..\windows\win.ini` (Windows).
- Bypasses (the 6 labs): (1) none; (2) absolute path `/etc/passwd`; (3) non-recursive strip -> nested `....//`/`....\/`; (4) superfluous URL-decode -> `%2e%2e%2f` or double `%252e%252e%252f`, also `..%c0%af`/`..%ef%bc%8f`; (5) start-of-path validation -> prepend base `/var/www/images/../../../etc/passwd`; (6) extension validation -> null byte `../../../etc/passwd%00.png`.
- Impact: read app code/data, back-end creds, OS files; sometimes WRITE -> takeover.
- Bounty: n/a (reference, 6 labs).
- Lesson: walk the ladder - absolute -> nested -> URL/double-encode -> prepend base -> null-byte. Only fix = canonicalize then verify the path starts with the base dir (`getCanonicalPath().startsWith(BASE)`); blacklisting `../` fails.
