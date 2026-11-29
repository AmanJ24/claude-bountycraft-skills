# Extracted: Acunetix upload forms threat
Source: 07-acunetix-htaccess-double-extension.md | https://www.acunetix.com/websitesecurity/upload-forms-threat/

- Vuln type / sub-variant: .htaccess config-upload + Apache double-extension execution.
- Target type: Apache servers where upload lets you place a .htaccess, or AddHandler misconfig.
- Recon signal: can you upload .htaccess? does Apache use AddHandler (any `.php` anywhere executes)?
- Root cause: directory-level config override + Apache multi-extension handling.
- Exploitation steps: upload `.htaccess` with `AddType application/x-httpd-php .jpg` then upload a `.jpg` with PHP -> executes; OR `index.php.123` (`.123` unknown MIME -> Apache falls back to `.php` -> executes); OR AddHandler misconfig -> `shell.php.jpg` executes.
- Bypasses: double-ext, unknown-last-ext fallback.
- Impact: RCE.
- Bounty: n/a (reference).
- Lesson: `.htaccess AddType` makes a benign extension executable - the highest-value blacklist bypass when config upload is possible (= PortSwigger blacklist lab). Apache AddHandler (vs AddType) executes ANY filename containing `.php`. Fix: whitelist + random filename + off-webroot + deny config upload.
