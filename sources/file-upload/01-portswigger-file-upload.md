# PortSwigger Web Security Academy - File upload vulnerabilities (topic)
Source: https://portswigger.net/web-security/file-upload
Scraped: 2026-11-29

## What / impact
Server allows uploads without validating name/type/contents/size. Worst case: an uploaded server-side script (.php/.jsp) is EXECUTED as code -> web shell -> full server control. Other impacts: overwrite critical files (same name), upload to unexpected locations (+ traversal), DoS (fill disk), source disclosure, stored XSS (SVG/HTML), XXE (XML-based files).

## How servers handle static files
Server parses the path -> file extension -> MIME mapping. Non-executable -> contents served. Executable AND server configured to execute that type -> runs the script. Executable but NOT configured -> error, OR sometimes served as plain text (source leak). The `Content-Type` RESPONSE header often reflects the extension/MIME mapping.

## Web shell
`<?php echo system($_GET['command']); ?>` then `GET /exploit.php?command=id`. File-read one-liner: `<?php echo file_get_contents('/path/file'); ?>`.
LAB (APPRENTICE): RCE via web shell upload (unrestricted).

## Flawed validation and bypasses
### Content-Type / MIME (client-controlled)
multipart/form-data part has its own `Content-Type` (e.g. image/jpeg). If the server trusts this header without checking contents, change it (Burp) - upload a .php with `Content-Type: image/jpeg`.
LAB (APPRENTICE): Content-Type restriction bypass.

### Prevent-execution-in-upload-dir -> path traversal to an executable dir
The upload dir may be configured non-executable, but other dirs execute. Put a traversal in the `filename` field (`../`) to write the script to an executable directory.
LAB (PRACTITIONER): web shell upload via path traversal.
Note: the same domain may front a reverse proxy/load balancer -> other backend servers configured differently.

### Insufficient blacklist of extensions
Blacklist `.php` is bypassable with alternative executable extensions: `.php5`, `.shtml`, `.phtml`, `.pht`, `.phar`, etc.
#### Override server config
Upload a directory-level config to map a benign extension to an executable MIME:
- Apache `.htaccess`: `AddType application/x-httpd-php .l33t` (then upload shell.l33t).
- IIS `web.config`: `<mimeMap fileExtension=".json" mimeType="application/json"/>` style.
These config files normally aren't HTTP-accessible, but if upload lets you place one, you map a custom extension to execute.
LAB (PRACTITIONER): extension blacklist bypass (via .htaccess).

### Obfuscating extensions
- Case: `exploit.pHp` (validation case-sensitive, MIME mapping not).
- Multiple extensions: `exploit.php.jpg` (parse-dependent).
- Trailing chars: `exploit.php.` / trailing whitespace (stripped later).
- URL-encode / double-encode dots/slashes: `exploit%2Ephp`.
- Semicolon / URL-null-byte before the extension: `exploit.asp;.jpg` or `exploit.asp%00.jpg` (high-level validation vs low-level C/C++ filename handling discrepancy).
- Multibyte unicode -> null/dot after normalization: `xC0 x2E`, `xC4 xAE`, `xC0 xAE` -> `x2E`.
- Non-recursive strip: `exploit.p.phphp` -> stripping `.php` once leaves `.php`.
LAB (PRACTITIONER): obfuscated file extension.

### Flawed content validation
Server verifies intrinsic properties: image dimensions (a PHP script has none), or magic bytes/signature (JPEG starts `FF D8 FF`). Bypass with a POLYGLOT: use ExifTool to embed PHP in image metadata so the file is a valid image AND executes as PHP.
LAB (PRACTITIONER): RCE via polyglot web shell upload.

### Race conditions
Hardened frameworks upload to a temp sandbox, randomize name, validate, then move. Custom code sometimes uploads directly then deletes if invalid (AV scan window) - for the few ms the file exists, request it to execute.
LAB (EXPERT): web shell upload via race condition.
URL-based upload race: server fetches a URL to a temp dir; if the random dir name uses `uniqid()` it's brute-forceable; extend the processing window with a large file (payload first + padding).

## Without RCE
- Stored XSS via uploaded HTML/SVG `<script>` - ONLY if served from the SAME ORIGIN (same-origin policy).
- XXE via uploaded XML-based files (.doc/.xls/SVG) parsed server-side.

## PUT method uploads
If the server supports `PUT`: `PUT /images/exploit.php` with `Content-Type: application/x-httpd-php` + PHP body. Probe with `OPTIONS`.

## Prevention
Whitelist extensions (not blacklist); filename must not contain `../`; rename uploaded files (avoid collisions); don't move to permanent fs until validated; use an established framework for upload preprocessing; (and: store off-webroot / no-exec, validate contents by re-encoding).
