# Extracted: Mostafa Lashin LFI->RCE
Source: 03-lashin-lfi-to-rce.md | https://medium.com/@lashin0x/local-file-inclusion-to-remote-code-execution-rce-bea0ec06342a

- Vuln type / sub-variant: LFI -> RCE via wrappers and log poisoning.
- Target type: PHP `include($_GET['page'])`.
- Recon signal: `?page=` includes a file; php://filter returns base64.
- Root cause: include sink with user path.
- Exploitation steps: `php://filter/convert.base64-encode/resource=/etc/passwd` (+ `zlib.deflate` for big files, decode with base64 then `zlib.decompress(d,-15)`); php filter-CHAIN generator `--chain '<?php system("id");?>'` for no-file RCE; log poisoning (`User-Agent: <?php ...?>` -> include `/var/log/apache2/access.log`).
- Bypasses: wrappers to defeat "it only includes".
- Impact: source disclosure -> RCE.
- Bounty: n/a.
- Lesson: two routes - wrappers (filter read / filter-chain exec) and write-then-include (log). Base64-read source first.
