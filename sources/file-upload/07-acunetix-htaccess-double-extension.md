# Acunetix - File Upload Bypass: Upload Forms Threat
Source: https://www.acunetix.com/websitesecurity/upload-forms-threat/
Scraped: 2026-11-29 (from search excerpt)

## Blacklist weakness
Case bypass `.phP`/`.PhP`/`.pHP`. Whitelist is far better.

## .htaccess config upload (Apache) - make a benign extension executable
Upload an `.htaccess` with:
```
AddType application/x-httpd-php .jpg
```
Then upload a `.jpg` containing PHP code -> executed as PHP. (Or `AddHandler php5-script .l33t` style.)

## Double extensions + Apache behavior
Apache maps extensions; a file can have multiple. If the LAST extension isn't a known MIME type, Apache uses the earlier one. `index.php.123` -> `.123` unknown -> interpreted as PHP and EXECUTED. So an attacker uploads `shell.php.123` to bypass a filter that only checks the last extension.
CRITICAL: if Apache uses `AddHandler application/x-httpd-php .php`, then ANY filename CONTAINING `.php` (`.php`, `shell.php.jpg`) executes as PHP -> `filename.php.jpg` bypasses validation AND executes. (Use `AddType` + full filename match, or `SetHandler` scoped, to avoid this.)

## Client-side validation
Done in the browser -> trivially bypassed by sending the HTTP POST directly (no browser).

## .htaccess as a blacklist protection (also weak)
Protecting the upload folder with an `.htaccess` that denies execution is itself a blacklist approach (not robust).

## Recommended fix
- `.htaccess` that ONLY allows access to whitelisted extensions (gif/jpg/jpeg/png) and prevents double-extension execution.
- Upload to a directory OUTSIDE the server root.
- Generate a RANDOM filename + append the validated extension.
