# PayloadsAllTheThings - Upload Insecure Files
Source: https://swisskyrepo.github.io/PayloadsAllTheThings/Upload%20Insecure%20Files/
Scraped: 2026-11-29 (from search excerpt)

## Default executable extensions to try
PHP: `.php .php3 .php4 .php5 .php7` and less-known `.pht .phps .phar .phpt .pgif .phtml .phtm .inc`. ASP: `.asp .aspx .cer .asa`. JSP: `.jsp .jspx .jsw .jsv .jspf`. Perl/CGI: `.pl .cgi`. ColdFusion: `.cfm`. Also `.shtml` (SSI).
Content-driven: `.svg` (XXE, XSS, SSRF), `.xml` (XXE).

## Upload tricks
- Double extension: `.jpg.php`, `.png.php5`.
- Reverse double extension (Apache misconfig where anything with `.php` anywhere executes, not just trailing): `.php.jpg`.
- Null byte (works against `pathinfo()`): `.php%00.gif`, `.php\x00.png`, `.php%00.jpg`.
- Windows: `fopen`/`move_uploaded_file` convert `foo.php` followed by `\x2E`(.)/`\x2F`(/)/`\x5C`(\) back to `foo.php` (trailing-dot/slash strip).
- Content-Type spoof: change `application/x-php` / `application/octet-stream` to `image/gif`/`image/png`/`image/jpeg` to disguise as image.
- PHP content-types to try (when content-type must be PHP-ish): `text/php`, `text/x-php`, `application/php`, `application/x-php`, `application/x-httpd-php`, `application/x-httpd-php-source`.

## Key insight
Match the bypass to the WHERE: extension check (obfuscate/alt/double/null), MIME check (spoof content-type), magic-byte check (prepend signature), serve-side config (upload .htaccess/web.config). Combine several at once against aggressive filters.
