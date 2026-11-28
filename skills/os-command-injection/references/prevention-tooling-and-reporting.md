# Prevention, tooling, CVEs, and reporting

Distilled from notes 02, 04, 06, 07, 15, 16, 18, 19. Paraphrased.

## Prevention (per-language; attacker value: know what's actually safe)
- **Don't shell out** - use language-native APIs: `os.makedirs`/`Files.createDirectories`/`fs.mkdir`; an HTTP client instead of curl; libvips/Pillow/ImageSharp instead of ImageMagick. The shell is the attack surface; remove it.
- **If you must spawn a process, use LIST-FORM (no shell), each arg a separate element:**
  - Python: `subprocess.run(["nmap","-sT",target], shell=False, check=True)` - NEVER `shell=True` / `os.system` / `os.popen` with interpolation.
  - Node: `execFile('ping',['-c','1',host])` or `spawn` without `shell` - NEVER `exec()`/`execSync()` with interpolation.
  - Java: `ProcessBuilder("ping","-c","1",host)` or `Runtime.exec(String[])` - NEVER `Runtime.exec(String)` (deprecated since 18, splits on whitespace).
  - Go: `exec.Command("ping","-c","1",host)` - NEVER `exec.Command("sh","-c",...)`.
  - PHP: `proc_open(['ping','-c','1',$host],...)` array form (7.4+), or `escapeshellarg` (NEVER `escapeshellcmd`).
  - Ruby: `File.open` not `Kernel#open`; `system("ping","-c","1",host)` (multi-arg, no shell) not `system("ping ... #{host}")`.
- **`--` end-of-options sentinel** before user positional args, to stop argument injection: `git clone -- "$URL"`, `curl -- "$URL"`, `rm -- "$FILE"`, `grep -- "$PATTERN" file`. (Note: curl still treats later args as URL operands; also `--globoff`.)
- **Allowlist values:** numeric `^\d+$`, hostname RFC-1123 regex, IP via the language's IP type. Reject metacharacters `& | ; $ > < \` \ ! ' " ( )` and whitespace. Hardcode the command and required options.
- **Defense in depth:** least privilege / isolated single-task accounts; seccomp/AppArmor/Windows job objects; log every exec and alert on shell metacharacters in args.
- **ImageMagick/GraphicsMagick:** `policy.xml` disabling PS/EPS/PDF/MVG/MSL coders + magic-byte validation + patched Ghostscript (note 16).

## Tooling
- **commix** (note 02): automated detection+exploitation (classic/blind/time/OOB), injection points GET/POST/header/cookie/multipart, OS fingerprint, pseudo-shell. Verify manually FIRST - premature automated payloads trip rate limits/WAFs. Detection should favor light, targeted probes.
- **interactsh / Burp Collaborator / dnsbin** for OOB.
- **GTFOBins** (post-injection Unix privesc via SUID/sudo binaries) / **LOLBAS** (Windows living-off-the-land).
- White-box: Semgrep taint rules from request data -> shell execution.

## CVE corpus (fingerprint -> known PoC)
- CVE-2016-3714 (ImageTragick), CVE-2017-8291 (Ghostscript -dSAFER escape; Basecamp note 16), CVE-2017-17405 (Ruby Net::FTP Kernel#open; note 18).
- CVE-2019-7256 / CVE-2022-31499 (Nortek eMerge E3; note 19), CVE-2019-25224 (WordPress DB Backup mysqldump, 70k installs; note 02).
- 2024 wave: CVE-2024-4577 (PHP-CGI Windows best-fit, mass-exploited), CVE-2024-3400 (PAN GlobalProtect pre-auth, nation-state), CVE-2024-23897 (Jenkins CLI args4j argument injection), CVE-2024-21887 (Ivanti, chained w/ CVE-2023-46805), CVE-2024-20399 (Cisco NX-OS CLI), CVE-2024-3721 (TBK DVR, Mirai), FG-IR-24-344 (Fortinet FortiOS CLI). Pattern: network-device web/CLI boundary passing user strings into the device CLI unescaped.

## Reporting
1. **Classify + channel:** command injection (metacharacter) vs argument injection (`-`-flag) vs delegate/library sink; the channel used (reflected output/error, proportional time, webroot file, OOB callback), with the exact request.
2. **Minimal safe proof:** `echo` a unique token; a `sleep` shown to be PROPORTIONAL (N and 2N); or a single DNS/HTTP callback carrying `whoami` to your host. NOT a reverse shell, NOT destruction, NOT DoS, NOT reading real user data.
3. **Escalation + blast radius:** RCE as which user (`whoami` -> www-data/lighttpd/SYSTEM), what it reaches (internal network, credential DB at a known path, cloud metadata). Name the binary/sink + OS/shell.
4. **Fix:** the per-language list-form + `--` sentinel + allowlist above; for delegate RCE, policy.xml + magic validation; for library sinks, `File.open`/`execFile`/array `proc_open`.

## Disclosure note
"Confirming" command injection runs code on production - the highest-impact web bug. Stay in an authorized, in-scope program; use the smallest proof; no DoS; never pivot, read real data, or drop a shell outside an explicit engagement (see `../../CLAUDE.md`). Real disclosed examples here (Imgur gm-convert, Basecamp $5k, Ruby Net::FTP, Synack eMerge) used bounded PoCs (ps aux to attacker, ping, whoami over DNS).
