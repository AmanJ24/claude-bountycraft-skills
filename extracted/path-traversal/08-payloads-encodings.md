# Extracted: payloads / encodings / interesting files (PATT + OWASP)
Source: 08-payloads-encodings-and-interesting-files.md

- Vuln type / sub-variant: encoding-bypass + target-file reference.
- Target type: any traversal/LFI sink.
- Recon signal: which layer filters (app strip vs WAF vs suffix check).
- Root cause: naive `../` blacklist / single-decode / suffix check.
- Exploitation steps (encodings): plain `../`/`..\`; absolute; nested `....//`/`.../.../`; URL `%2e%2e%2f`/`..%2f`/`%2e%2e%5c`; double `%252e%252e%252f`; overlong `..%c0%af`/`..%c1%9c`/`..%ef%bc%8f`; null `%00`; long-path `/././.`x4096.
- Interesting files: Linux `/etc/passwd`,`/proc/self/environ`,`~/.ssh/id_rsa`,`.env`,`wp-config.php`,`secrets.yml`,`secret_key_base`; Windows `win.ini`,`web.config`,`drivers\etc\hosts`; cloud `~/.aws/credentials`,`/var/run/secrets/kubernetes.io/serviceaccount/token`.
- Bypasses: match encoding to filter location (double-encode vs nested vs null-byte vs prepend-base).
- Impact: read -> config secret -> ATO/RCE pivot.
- Bounty: n/a.
- Lesson: prove with ONE marker file then read the app's OWN config secret (framework key/DB creds) to show real impact; don't exfiltrate user data. Canonicalize-and-verify-prefix beats all encodings.
