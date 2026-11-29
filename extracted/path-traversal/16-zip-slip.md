# Extracted: Zip Slip (archive-extraction traversal)
Source: 16-zip-slip-archive-extraction.md | Snyk research

- Vuln type / sub-variant: WRITE-side path traversal (the mirror of read traversal).
- Target type: any server-side archive extraction (zip/tar/jar/war/apk) - import/backup/theme/plugin upload.
- Recon signal: an "upload + extract" feature; test an archive whose entry NAME contains `../`.
- Root cause: output path = extractDir + entry.getName(), entry name not validated (attacker-controlled metadata); most libs don't sanitize.
- Exploitation steps: craft an archive with entry name `../../../../var/www/html/shell.php` (or `..\..\` Windows); on extract it writes outside the target dir. Python: `z.writestr('../../../../var/www/html/shell.php', '<?php system($_GET["c"]);?>')`.
- Bypasses: n/a (it IS the bug).
- Impact: arbitrary file WRITE -> RCE (web-shell, cron `/etc/cron.d/`, `~/.ssh/authorized_keys`, overwrite app binary/jar).
- Bounty: varies (often high - RCE).
- Lesson: traversal's write twin. `../` in an archive entry name -> overwrite arbitrary files -> RCE. Affected Java/Node/Python(tarfile CVE-2007-4559)/Go/.NET. Fix: canonicalize each output path, verify base-dir prefix; Python 3.12+ `extractall(filter='data')`. Cross-ref file-upload (other write->RCE primitive).
