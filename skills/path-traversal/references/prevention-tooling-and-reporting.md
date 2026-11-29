# Prevention, tooling, reporting (incl. Zip-Slip write-side)

Distilled from notes 01, 08, 11, 12, 16. Paraphrased.

## Zip-Slip (the write-side twin) - note 16
When an app extracts a user archive (zip/tar/jar/war/apk) and builds the output path as `extractDir + entry.getName()` without validating the entry name, a `../` entry writes OUTSIDE the target dir.
- Build: `zipfile`/`tarfile` with an entry named `../../../../var/www/html/shell.php`.
- Escalate: overwrite a web-root script, `/etc/cron.d/<x>`, `~/.ssh/authorized_keys`, `.bashrc`, a reloaded config, or an app binary/jar -> RCE.
- Affected historically: Java libs, Node (adm-zip/unzipper), Python (`tarfile` CVE-2007-4559, pre-3.12 `extractall`), Go, Ruby, .NET.
- Detect: any "import/upload+extract" feature; test an entry name with `../`.

## Prevention (all path sinks)
- **Best**: don't pass user input to filesystem APIs. Map an ID to a server-side filename instead of taking a path.
- **If unavoidable**: (1) allowlist the permitted values, or verify input is alphanumeric-only / has no path separators; (2) append to the base dir, then CANONICALIZE via the platform API and verify the canonical path starts with the base dir: `File f = new File(BASE, userInput); if (f.getCanonicalPath().startsWith(BASE)) {...}` / Python `os.path.realpath` + prefix check / Node `path.resolve` + `startsWith`.
- Decode input fully BEFORE validating (defeat double-encoding); reject after a single canonicalization pass.
- **LFI-specific**: never `include` a user-derived path; disable `allow_url_include`/`allow_url_fopen`; restrict/disable dangerous wrappers (`phar`, `expect`); `open_basedir` to contain reads.
- **Archive extraction**: resolve each entry's output path and verify the base-dir prefix BEFORE writing; Python 3.12+ `tarfile.extractall(filter='data')`; cap entry count/size (zip-bomb).
- Run the web process as an unprivileged user; keep secrets out of web-readable paths; rotate anything a URL could log (never accept tokens in GET).

## Tooling
- Fuzz: Burp Intruder "Fuzzing - path traversal" payloads, SecLists `Fuzzing/LFI`, ffuf/wfuzz with an LFI wordlist, Nuclei LFI templates.
- LFI->RCE: `php_filter_chain_generator.py` / Synacktiv `php_filter_chains_oracle_exploit` (no-file RCE); phpggc (phar/gadget); LFISuite/liffy (legacy).
- Source review: grep include/require/file_get_contents/readfile/fopen with request-derived paths (Wordfence approach).

## CVE / report corpus
GitLab #827052 $20k (file-copy traversal -> secret_key_base -> Marshal-cookie RCE); Grafana CVE-2021-43798 (unauth `/public/plugins/<id>/..%2f..` read, mass-exploited 0-day); curl file:// #3445174; Lichess #3181066; Apache CVE-2021-41773 / CVE-2021-42013 (path-normalization traversal -> file read / RCE with mod_cgi); tarfile CVE-2007-4559 (zip-slip class).

## Reporting
1. **Sink + escape + marker**: exact request, parameter, the traversal/encoding used, and a benign file (`/etc/passwd`/`win.ini`) proving you left the intended directory.
2. **Real impact, redacted**: read ONE app config secret (framework key / DB creds) and redact its value; state what it unlocks (forged-cookie ATO, DB access, deserialization RCE). For LFI->RCE, one benign `id`.
3. **Reproduction**: stack, sink, bypass used, authenticated or not (unauth = higher severity), escalation path.
4. **Fix**: canonicalize-and-verify-prefix + allowlist; disable wrappers/allow_url_include; validate archive entry paths.

## Disclosure note
Traversal/LFI reaches real files and real secrets. Prove with one marker + one redacted app-secret (or one benign `id`). Never exfiltrate user data, never read private keys/`/etc/shadow` beyond proving the path, clean up poisoned logs/sessions and zip-slip test files, authorized/in-scope targets only. See ../../CLAUDE.md.
