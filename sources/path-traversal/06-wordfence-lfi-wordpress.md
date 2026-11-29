# Wordfence - How to Find LFI Vulnerabilities in WordPress Plugins and Themes (2025)
Source: https://www.wordfence.com/blog/2025/10/how-to-find-local-file-inclusion-lfi-vulnerabilities-in-wordpress-plugins-and-themes/
Scraped: 2026-11-29 (from search excerpt)

## Where LFI hides in WP plugins/themes (recon)
PHP sinks reached by user input: `include` / `include_once` / `require` / `require_once`, and file-read funcs (`file_get_contents`, `fopen`, `readfile`) on a path built from `$_GET`/`$_POST`/`$_REQUEST`. Common: template/view loaders (`?template=`, `?view=`, `?page=`), AJAX handlers (`admin-ajax.php?action=...&file=`), download/export endpoints, "load more" partials. Grep plugin source for include-with-variable.

## LFI -> RCE techniques (as reported in WP ecosystem)
### Log poisoning
Write PHP into a log the web server writes (access/error log, or a plugin-specific log file), then include that log via the LFI to execute. Requires: the log is writable by the web server, readable by PHP, and its path reachable by the LFI. Reporters chained to RCE by poisoning a readable log and including it.
### php://filter (source/secret disclosure)
`php://filter/convert.base64-encode/resource=wp-config.php` reads PHP source as base64 WITHOUT executing it -> leak `wp-config.php` (DB creds, AUTH keys/salts). With the salts an attacker can forge auth cookies -> admin.

## Impact
From arbitrary file read (wp-config.php secrets -> DB access, cookie forgery) to full RCE (log poisoning). Even a "read" LFI on WordPress is critical because wp-config.php hands over the site.

## Lesson / pattern
In plugin/theme code, any `include($_GET[...])`-shaped sink is an LFI. The highest-value read is always the app's config (`wp-config.php` / `.env` / `config.php`) via `php://filter`; escalate to RCE via log poisoning. CMS plugins are a rich, recurring LFI source (new CVEs monthly).
