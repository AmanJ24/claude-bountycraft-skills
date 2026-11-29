# Getting the file executed: config upload, traversal, PUT, race conditions

Distilled from notes 01, 04, 07, 11. Paraphrased. Half two - making the uploaded file land where it runs. Often the upload DIR is non-executable; these get around that.

## Server-config upload (make a benign extension executable)
If the upload lets you place a directory-level config file:
- **Apache `.htaccess`**: upload `.htaccess` containing `AddType application/x-httpd-php .l33t` (or `.jpg`), then upload `shell.l33t` with PHP -> executed. This is the PortSwigger "extension blacklist bypass" lab solution. Also `AddHandler php-script .xyz`.
- **IIS `web.config`**: upload a `web.config` that maps a custom extension to an executable handler.
These config files aren't normally HTTP-accessible, but if you can upload one, you redefine what executes in that directory.

## Apache AddHandler misconfig (note 07)
If the server uses `AddHandler application/x-httpd-php .php` (vs `AddType` + exact match), ANY filename CONTAINING `.php` executes: `shell.php.jpg`, `shell.php.anything`. Also `index.php.123` where `.123` is an unknown MIME -> Apache falls back to the `.php` mapping -> executes. => reverse/multi double-extension works.

## Path traversal to an executable directory (note 01)
The upload directory may be configured non-executable, but other directories execute. Put a traversal in the `filename` field to write the script elsewhere:
```
Content-Disposition: form-data; name="file"; filename="../shell.php"
```
(URL-encode if needed: `..%2fshell.php`.) PortSwigger "web shell upload via path traversal" lab. Note: the domain may front a reverse proxy/load balancer -> backend servers configured differently.

## Windows filename quirks (note 11, 04)
Windows strips a TRAILING SPACE or DOT when saving: `shell.asp ` / `shell.asp.` -> saved as `shell.asp` -> executes (Starbucks RCE). PHP `fopen`/`move_uploaded_file` on Windows convert `foo.php` followed by `.`/`/`/`\` back to `foo.php`. NTFS `::$DATA` ADS: `shell.php::$DATA` saved as `shell.php`.

## PUT method (note 01)
If the server supports `PUT` (probe with `OPTIONS`): `PUT /images/exploit.php` with `Content-Type: application/x-httpd-php` + PHP body - upload without a web form.

## Race conditions (note 01, EXPERT)
- Validate-then-delete: some apps upload directly, then delete if invalid (AV scan window). For the few ms the file exists, request it to execute. Subtle; usually needs source.
- URL-based upload race: server fetches a URL to a temp dir; if the random dir name uses `uniqid()`, brute-force it; extend the processing window with a large file (payload first + padding bytes) so you have time to guess/request.

## Removable restriction parameter (note 11)
A client-driven param like `allow_file_type_list=jpg;gif;png` can sometimes be DELETED entirely to drop the restriction -> arbitrary type accepted (then chain to XXE if office/XML is parsed).

## Decision
If the file uploads but won't execute: (1) can I upload a config file (.htaccess/web.config)? (2) can I traverse `filename` to an exec dir? (3) does Apache AddHandler let `.php.jpg` run? (4) Windows trailing-space/dot? (5) PUT? (6) a race window? (7) is there a removable restriction param?
