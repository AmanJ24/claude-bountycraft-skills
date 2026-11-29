# Clear Gate - File Upload RCE Exploitation (Sagiv Michael, 2024)
Source: https://www.clear-gate.com/blog/exploiting-a-file-upload-mechanism-to-gain-rce/
Scraped: 2026-11-29 | Real-world WordPress pentest

## Target type
WordPress complaint form accepting photo attachments (PHP backend).

## The 3 conditions for file-upload RCE
1. A file upload mechanism exists.
2. Know the DESTINATION FOLDER where files are stored.
3. Understand how the FILENAME is saved.
(Confirmed #1; got #2 and #3 by uploading a normal PNG - the server response returned the ABSOLUTE file path, disclosing storage location + naming convention. Path disclosure in the response is a key enabler.)

## Bypass (extension + content-type)
Restriction blocked `.php`. Bypass: `image.png.php` (png before php) + `Content-Type: image/png`. Confirmed with `<?php echo 123 ?>` -> GET the file returned "123" = PHP executed. (Found quickly with the Upload_Bypass tool by the author.)

## WAF function bypass (important nuance)
Upload of `<?php system($_GET["cmd"]);?>` was BLOCKED by the WAF (detects `system`). Tried `passthru()`, `shell_exec()` - also blocked. But `<?php exec($_GET["cmd"]); ?>` with `exec()` was ALLOWED -> RCE. (The WAF blocklisted specific function names, not all command-exec functions.)

## Impact
Full system takeover: all WordPress databases, FTP credentials, more.

## Mitigation (from the writeup)
Validate MIME = content matches format; allowlist extensions (not denylist); do NOT return the full upload path in the response; anti-malware scan; disable execution of uploaded files.

## Lesson / pattern
Before exploiting, establish the 3 conditions - especially leak the storage path (a verbose response disclosing the absolute path is the enabler; without it you can't request the shell). `image.png.php` + spoofed content-type beats both extension and MIME checks on a PHP backend. A WAF that blocks `system`/`passthru`/`shell_exec` may miss `exec`/`popen`/backticks/`proc_open` - rotate the exec function (cross-ref os-command-injection obfuscation). Tool: Upload_Bypass automates the bypass discovery.
