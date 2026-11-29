# Extracted: Wordfence LFI in WordPress
Source: 06-wordfence-lfi-wordpress.md | https://www.wordfence.com/blog/2025/10/...

- Vuln type / sub-variant: LFI in WP plugins/themes (source review + exploitation).
- Target type: plugin/theme `include/require/file_get_contents/readfile` fed by `$_GET/$_POST/$_REQUEST`; template loaders, AJAX `admin-ajax.php?action=...&file=`, download/export endpoints.
- Recon signal: grep plugin source for include-with-variable; `?template=/?view=/?page=`.
- Root cause: user input in an include/read path, no allowlist.
- Exploitation steps: `php://filter/convert.base64-encode/resource=wp-config.php` (leak DB creds + AUTH keys/salts -> forge auth cookies -> admin); log poisoning (readable log + LFI) -> RCE.
- Bypasses: n/a.
- Impact: wp-config.php secrets -> site takeover; log poisoning -> RCE.
- Bounty: n/a (CVE ecosystem).
- Lesson: `include($_GET[...])`-shaped sink = LFI; highest-value read is always app config (`wp-config.php`/`.env`/`config.php`); CMS plugins are a recurring monthly LFI source.
