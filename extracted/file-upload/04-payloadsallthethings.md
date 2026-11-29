# Extracted: PayloadsAllTheThings Upload Insecure Files
Source: 04-payloadsallthethings-upload.md | https://swisskyrepo.github.io/PayloadsAllTheThings/Upload%20Insecure%20Files/

- Vuln type / sub-variant: extension + content-type bypass reference.
- Target type: PHP/ASP/JSP/CF backends.
- Recon signal: which executable extensions the server runs.
- Root cause: flawed extension/content-type checks.
- Exploitation steps: try PHP `.php .php3-7 .pht .phps .phar .phtml .inc`; ASP `.asp .aspx .cer .asa`; JSP `.jsp .jspx`; content-driven `.svg`/`.xml` (XXE/XSS/SSRF).
- Bypasses: double-ext `.jpg.php`, REVERSE double-ext `.php.jpg` (Apache "anything with .php executes"), null byte `.php%00.gif` (pathinfo), Windows fopen/move_uploaded_file strip trailing `.`/`/`/`\`, content-type spoof to image/gif, PHP content-types (text/x-php, application/x-httpd-php).
- Impact: RCE.
- Bounty: n/a (reference).
- Lesson: reverse double-extension `.php.jpg` exploits Apache AddHandler misconfig (executes any filename containing `.php`); Windows trailing-char strip (`.php.`/`.php `) via fopen/move_uploaded_file. Match the bypass to the validation layer; combine.
