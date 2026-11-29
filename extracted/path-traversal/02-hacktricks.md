# Extracted: HackTricks LFI/file-inclusion
Source: 02-hacktricks-lfi-wrappers-rce.md | https://hacktricks.wiki/en/pentesting-web/file-inclusion/

- Vuln type / sub-variant: LFI + the full LFI->RCE toolkit (wrappers + poisoning).
- Target type: `include()/require()` (PHP exec) or file-read sink fed by `?file=/?page=/?include=` etc.
- Recon signal: top-25 LFI params (`?file ?page ?include ?inc ?path ?view ?template ?lang ?doc ?content ...`); response reflects/executes an included file.
- Root cause: user path reaches an include/read sink.
- Exploitation steps: read-only -> `php://filter/convert.base64-encode/resource=index.php` (leak source). Exec -> `data://text/plain;base64,...`, `expect://id`, `php://input`+POST body, `phar://` (exec stub + metadata deser on any file op), `zip://upload.zip%23rce.php`, or the convert.iconv FILTER-CHAIN (no writable file).
- Bypasses: absolute path discards base in Python `os.path.join`; Java dir-request -> listing; wrapper names case-insensitive.
- RCE routes: log poisoning (User-Agent -> access.log), access-log TOKEN theft (`?token=` logged -> replay = auth bypass), `/proc/self/environ` (reflected UA), `/proc/PID/fd` brute, PHP session file `/var/lib/php/sessions/sess_<id>`, mail `/var/mail/<user>`, uploaded-file metadata include.
- Impact: source/secret disclosure -> RCE.
- Bounty: n/a (reference).
- Lesson: traversal=READ, LFI=EXECUTE. Always php://filter the app source first to find the pivot; then poison a server-writable file (session most reliable) or use the no-file filter-chain.
