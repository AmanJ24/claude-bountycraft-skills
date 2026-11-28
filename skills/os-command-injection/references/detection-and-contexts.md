# Detection and attack surface

Distilled from notes 01, 02, 03, 04, 05, 07, 19. Paraphrased. Where command injection hides and how to confirm it.

## Shell metacharacters (the primitives)
- Command separators both Windows + Unix: `&`, `&&`, `|`, `||`.
- Unix-only separators: `;`, newline (`0x0a` / `\n`, URL-encoded `%0a`).
- Unix inline execution (substitution): `` `cmd` `` and `$(cmd)`.
- Behavior differs subtly: `;` sequential; `&&` on success; `||` on failure; `&` background (Unix) / sequential (Windows cmd); `|` pipe. Pick based on whether the preceding command succeeds (use `||` after a bogus filename, `&&`/`;` after a benign one).
- If your input is inside quotes in the original command, terminate the quote (`'` or `"`) before the metacharacter. Append a trailing separator (`&` / `#`) so the rest of the original command doesn't break your injection.

## Detection probes
1. **Echo marker (in-band):** `& echo h4x &`, `; echo h4x`, `| echo h4x`, `` `echo h4x` ``, `$(echo h4x)`. The marker appears (and often a `command not found` for the leftover original arg).
2. **Proportional time oracle (blind):** `; sleep 10` / `& ping -c 10 127.0.0.1 &` (Unix) / `& ping -n 11 127.0.0.1` / `| timeout 10` (Windows) / `; perl -e 'sleep 10';` (fallback). Re-test with a DIFFERENT N - the response time MUST track N (0->fast, 10->~10s). A single delay is not proof (note 19).
3. **Argument-injection probe:** send a value starting with `-`/`--` where a filename/URL/number is expected; fingerprint the wrapped binary with a benign flag (image param ` -rotate 90`).
4. **Detection signals (note 07):** output reflection (stdout like `uid=0(root)`), error reflection (`/bin/sh: 1:` / `is not recognized`), differential (`&& true` vs `&& false ||` -> different bodies), Collaborator DNS/HTTP hit, file-write reflection.

## OS / shell fingerprint
- `is not recognized as an internal or external command` -> Windows cmd.exe (`&`/`&&`, not `;`).
- `/bin/sh: 1: ...` -> Unix.
- `%COMSPEC%`/`%USERNAME%` reflected -> Windows; `$HOME`/`$USER` -> Unix.
- `; echo ${BASH_VERSION:0:1}` -> 4/5 = bash (bashisms like BASH_ENV reachable), empty = sh/dash.
- Conditional fingerprint (blind): `` `uname | grep Linux && sleep 5` `` - delays only if Linux AND the shell logic ran (note 19).

## Attack surface catalog
- **Network/diagnostic tools:** ping, traceroute, nslookup/dig, whois, SNMP walk, "test connection" on routers/IoT/appliances (notes 02, 19). Classic: router `ping -c 4 '<userInput>'`.
- **Media/document processors:** ImageMagick/GraphicsMagick (+Ghostscript delegate), ffmpeg, ExifTool, PDF/thumbnail/preview generators, SVG rasterizers (notes 15, 16, 04). Both argument injection (gm -write) and content-driven delegate RCE (Ghostscript).
- **Archive/backup:** tar, zip/unzip, 7z, mysqldump (notes 05, 07). tar `--use-compress-program`/`--checkpoint-action`.
- **CLI wrappers:** curl/wget ("website checker", "webhook tester"), git clone (CI/CD webhook URLs), ssh, find, maven (notes 03, 04, 07).
- **Filenames / paths:** upload names, FTP/HTTP-returned filenames (Ruby `Kernel#open` pipe, note 18), paths into `open`/`IO.read`.
- **Stored fields reused later** (second-order): registration email consumed by a mail/GPG/notification job (notes 02, 04). An immediate HTTP response is NOT proof - execution happens at the later sink.
- **CGI routers / network-device CLIs:** `/cgi-bin/x.cgi?topicurl=<handler>`; Cisco/Fortinet/Ivanti/PAN web->CLI boundary (note 04, 07).
- **Top-25 params (note 04):** cmd, exec, command, execute, ping, query, jump, code, reg, do, func, arg, option, load, process, step, read, function, req, feature, exe, module, payload, run, print.

## Where the sink lives (code patterns)
`system()`, `exec()`, `shell_exec()`, `passthru()`, `popen()`, `proc_open(string)` (PHP); `os.system`, `os.popen`, `subprocess.*(shell=True)` (Python); `child_process.exec`/`execSync` (Node); `Runtime.exec(String)` (Java, splits on whitespace -> argument injection); `` `...` `` / `IO.popen` / `Kernel#open("|...")` (Ruby); `Process.Start` with a shell (.NET). The sink may be in a different request than your input (second-order) or in a background worker (async) - use OOB when direct/time channels give false negatives.
