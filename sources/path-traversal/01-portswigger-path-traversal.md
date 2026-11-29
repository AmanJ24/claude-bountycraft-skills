# PortSwigger - Path traversal (topic + 6 labs)
Source: https://portswigger.net/web-security/file-path-traversal
Scraped: 2026-11-29

## What / impact
Path traversal (= directory traversal): read arbitrary files on the server - app code+data, back-end credentials, OS files (/etc/passwd). Sometimes WRITE arbitrary files -> modify app data/behavior -> full server takeover.

## Core mechanic
`<img src="/loadImage?filename=218.png">` reads `/var/www/images/218.png` (base dir + user filename via a filesystem API, no defense). Attacker: `filename=../../../etc/passwd` -> reads `/var/www/images/../../../etc/passwd` = `/etc/passwd`. `../` steps up one dir. Windows: both `../` and `..\` valid -> `..\..\..\windows\win.ini`.

## The 6 labs = the bypass ladder (each lab = one obstacle)
1. **Simple case** (APPRENTICE): no defense. `filename=../../../etc/passwd`.
2. **Absolute path bypass** (traversal stripped/blocked): use an absolute path from root - `filename=/etc/passwd` (no `../` needed).
3. **Non-recursive strip** (`../` stripped once, not looped): nested sequences `....//` or `....\/` -> after the inner `../` is removed, `....//` collapses back to `../`.
4. **Superfluous URL-decode** (server strips traversal before passing to app, e.g. in a URL path or multipart filename): URL-encode `../` = `%2e%2e%2f`, or double-encode = `%252e%252e%252f`. Non-standard encodings `..%c0%af`, `..%ef%bc%8f` may also work. (Burp Intruder "Fuzzing - path traversal" list.)
5. **Validation of start of path** (filename must start with the base folder e.g. `/var/www/images`): include the required base then traverse - `filename=/var/www/images/../../../etc/passwd`.
6. **Validation of file extension with null byte** (filename must end `.png`): null byte terminates the path before the required extension - `filename=../../../etc/passwd%00.png`.

## Prevention
Best: don't pass user input to filesystem APIs at all. Else two layers: (1) validate input - allowlist of permitted values, or verify alphanumeric-only; (2) after appending to the base dir, CANONICALIZE via a platform filesystem API and verify the canonical path starts with the expected base directory. Java example: `File file = new File(BASE_DIRECTORY, userInput); if (file.getCanonicalPath().startsWith(BASE_DIRECTORY)) { ... }`.

## Lesson / pattern
A file/path parameter that reaches a filesystem read is the sink. Submit `../` deep enough to reach root + a known file (/etc/passwd, win.ini); when blocked, walk the ladder: absolute path -> nested `....//` -> URL/double-encode -> prepend base folder -> null-byte before a required extension. Canonicalize-and-verify-prefix is the only robust fix; a blacklist of `../` is not.
