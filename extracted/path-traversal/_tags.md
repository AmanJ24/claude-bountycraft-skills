# Path Traversal / LFI extracted notes - tag index

## By primitive
- Read-only arbitrary file read: 01, 08, 11, 12 (+ all)
- LFI (include sink -> code exec): 02, 03, 04, 05, 06
- Write-side (archive extraction): 16

## By bypass (filter evasion)
- absolute path: 01, 04, 08
- nested / non-recursive strip (`....//`, `.../.../`): 01, 04, 08
- URL-encode `%2e%2e%2f` / `..%2f`: 01, 08, 12 (Grafana `..%2f`)
- double-encode `%252e%252e%252f`: 01, 04, 08
- UTF-8 overlong `..%c0%af`: 01, 04, 08
- null byte `%00` (+ forced-extension defeat): 01, 04, 08
- start-of-path / prepend-base: 01, 04, 08
- path truncation `/././.`x4096: 04, 08
- keyword filter (`passwd`) -> wrappers: 04
- language quirks (os.path.join absolute, Java dir-listing, Node `//` desync): 02, 04

## LFI -> RCE routes
- php://filter source disclosure: 02, 03, 04, 06, 08
- php filter-CHAIN (no writable file): 02, 03, 04
- data:// / expect:// / php://input: 02, 04
- phar:// deserialization: 02, 04 (cross-ref insecure-deserialization)
- zip:// inside upload: 02
- log poisoning (access log): 02, 03, 04, 05, 06
- SSH auth.log poisoning: 04
- access-log token theft (auth bypass, no exec): 02
- /proc/self/environ (reflected UA): 02, 04
- /proc/PID/fd brute: 02
- PHP session file poisoning: 02, 05
- mail poisoning /var/mail: 02
- uploaded-file metadata include (avatar+include): 02, 04 (cross-ref file-upload)

## Impact escalation
- file read -> framework signing secret -> serialized-cookie RCE: 11 (GitLab secret_key_base/Marshal)
- read -> config/DB secrets (wp-config.php, defaults.ini, grafana.db, .env, SECRET_KEY): 06, 08, 12, 04
- write -> web-shell/cron/ssh-key/binary overwrite -> RCE: 16

## Real-world disclosed
- 11 GitLab #827052 $20k (file-copy traversal -> RCE)
- 12 Grafana CVE-2021-43798 (unauth plugin-path traversal 0-day)

## Prevention (all): canonicalize path + verify base-dir prefix; allowlist; don't pass user input to filesystem APIs; disable dangerous wrappers/allow_url_include; archive: validate each entry's output path.

## Cross-refs: file-upload (mirror write->RCE), insecure-deserialization (phar + secret_key_base cookie), ssrf (file://), xxe (file://), os-command-injection (arg-injection file read).

## CVE/report corpus: GitLab #827052, Grafana CVE-2021-43798, curl file:// #3445174, Lichess #3181066, Apache CVE-2021-41773/42013 (path-normalization traversal->RCE), tarfile CVE-2007-4559 (zip-slip).
