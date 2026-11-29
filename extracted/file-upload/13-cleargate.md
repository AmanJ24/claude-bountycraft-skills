# Extracted: Clear Gate file upload RCE (WordPress)
Source: 13-cleargate-file-upload-rce.md | https://www.clear-gate.com/blog/exploiting-a-file-upload-mechanism-to-gain-rce/

- Vuln type / sub-variant: double-extension + content-type bypass -> PHP webshell, with WAF exec-function rotation.
- Target type: WordPress complaint form photo upload (PHP).
- Recon signal: the 3 conditions - (1) upload mechanism, (2) destination folder, (3) filename convention. Got #2/#3 from a PNG upload whose response disclosed the ABSOLUTE path.
- Root cause: extension restriction bypassable; WAF blocklists specific function names.
- Exploitation steps: `image.png.php` + `Content-Type: image/png` -> uploaded; confirm with `<?php echo 123 ?>` (GET returns 123). WAF blocked `system()`/`passthru()`/`shell_exec()` but ALLOWED `exec()` -> `<?php exec($_GET["cmd"]); ?>` -> RCE -> DB + FTP creds.
- Bypasses: png-before-php double-ext + MIME spoof; WAF function rotation (exec not blocklisted).
- Impact: full system takeover.
- Bounty: n/a (pentest).
- Lesson: establish the 3 conditions FIRST - a verbose response disclosing the absolute upload path is the enabler (without it you can't request the shell). `image.png.php` + spoofed content-type beats extension+MIME on a PHP backend. A WAF blocking system/passthru/shell_exec may miss exec/popen/backticks/proc_open - rotate the exec function (cross-ref os-command-injection obfuscation). Tool: Upload_Bypass.
