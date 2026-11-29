# Path Traversal / LFI - candidate sources (Find + Filter, 2026-11-29)

Autonomous run item 6/10. Scope = path traversal (directory traversal / arbitrary file read) AND
Local File Inclusion (LFI, where the path reaches an include()/require() sink -> code execution)
AND the LFI->RCE escalations. RFI noted but rare (allow_url_include). Impact tiers: arbitrary file
read (source/secrets/creds/keys) -> often the enabler for everything else; LFI->RCE (log poisoning,
PHP wrappers, session files, /proc, PHP filter-chain); file write/overwrite via traversal; zip-slip.

Cross-refs: file-upload skill (traversal via upload filename, the mirror-image bug), ssrf (file://,
url fetchers), os-command-injection (argument injection file read), xxe (file:// read). Keep this
skill about the READ/INCLUDE path primitive; point to those for their angles.

## Spine / references (methodology)
- [ ] 01 PortSwigger - Directory traversal (topic + labs). Spine: ../ , absolute path, nested
      traversal (....//), URL-encode %2e%2e%2f + double-encode %252e, start-with-folder bypass,
      null-byte %00 + extension-append defeat, validate-path-canonicalization. 6 labs.
      https://portswigger.net/web-security/file-path-traversal
- [ ] 02 HackTricks - File Inclusion / LFI + LFI2RCE via PHP filters (iconv filter-chain RCE,
      loknop/Synacktiv php_filter_chains_oracle_exploit). Modern no-file-needed LFI->RCE.
      https://hacktricks.wiki/en/pentesting-web/file-inclusion/ (+ /lfi2rce-via-php-filters.html)
- [ ] 03 Mostafa Lashin - LFI to RCE (php://filter base64/zlib, data://, log poisoning, methods).
      https://medium.com/@lashin0x/local-file-inclusion-to-remote-code-execution-rce-bea0ec06342a
- [ ] 04 bblabs.es - LFI full exploitation (payloads, null-byte, double-encoding, wrappers
      filter/data/expect/phar, log poisoning, LFI->RCE).
      https://bblabs.es/en/academy/basico/lfi-explotacion-completa
- [ ] 05 infosecwriteups - File Inclusion: dot-dot-slash to RCE via PHP sessions, log poisoning,
      wrapper chaining. https://infosecwriteups.com/exploiting-file-inclusion-from-dot-dot-slash-to-rce-using-php-sessions-log-poisoning-and-4db1bdf8ad77
- [ ] 06 Wordfence (2025) - Finding LFI in WordPress plugins/themes (log poisoning, php://filter,
      real reporter chains, recent). https://www.wordfence.com/blog/2025/10/how-to-find-local-file-inclusion-lfi-vulnerabilities-in-wordpress-plugins-and-themes/
- [ ] 07 verylazytech - LFI to RCE step by step (write primitive -> inject -> include).
      https://medium.verylazytech.com/lfi-to-rce-mastering-the-step-by-step-path-from-file-inclusion-to-full-shell-access-634c577056e2
- [ ] 08 OWASP / PayloadsAllTheThings - Directory Traversal + File Inclusion payload lists
      (encodings, wrapper list, interesting-files Linux/Windows). (reference to fold in)
- [ ] 09 HackerOne blog - Preventing Directory Traversal (canonicalization defense, the fix side).
      https://www.hackerone.com/blog/preventing-directory-traversal-attacks-techniques-and-tips-secure-file-access

## Real-world disclosed findings
- [ ] 11 GitLab #827052 (vakzz) - Arbitrary file read via UploadsRewriter (move issue), **$19,000**.
      https://hackerone.com/reports/827052
- [ ] 12 Grafana 8.x path traversal CVE-2021-43798 (MTN #1427086) - unauth plugin-asset traversal
      `/public/plugins/<id>/..%2f..%2f..%2fetc/passwd`, famous 0-day. https://hackerone.com/reports/1427086
- [ ] 13 curl file:// path traversal #3445174 - `../` not blocked in file:// handler, arbitrary read.
      https://hackerone.com/reports/3445174
- [ ] 14 Lichess / Lila #3181066 - path traversal -> arbitrary file read.
      https://hackerone.com/reports/3181066
- [ ] 15 theindiannetwork - $700 path traversal (quick real-world recon example).
      https://theindiannetwork.medium.com/how-i-earned-700-in-just-10-minutes-by-finding-a-path-traversal-vulnerability-ef311fe25515

## Known high-value to pull in scrape (not yet URL'd; search in scrape phase)
- [ ] PHP filter chain generator (loknop gist / synacktiv php_filter_chains_oracle_exploit) - the
      LFI-read-only -> RCE primitive with no writable file needed. Key modern technique.
- [ ] Zip-Slip (Snyk) - archive-extraction path traversal (../ in zip entry) -> write/overwrite -> RCE.
- [ ] /proc/self/environ + PHP session + /proc/self/fd log-poisoning variants.
- [ ] Windows path traversal specifics (\, UNC, 8.3 short names, ADS), and Java/Node/.NET read sinks.
- [ ] A famous unauth traversal CVE for breadth (e.g. Apache 2.4.49/.50 CVE-2021-41773/42013,
      or a recent one) as a real-world "read -> RCE" anchor.

## Filter rationale
Keep: writeups showing real root cause + escalation (read->RCE, or high-impact file read), ideally
disclosed. The HackTricks filter-chain + log poisoning + wrapper material is essential (modern
LFI->RCE without a writable file). GitLab $19k and Grafana CVE are the real-world anchors. Drop:
pure "I found ?file=../../etc/passwd" posts with no depth (keep one short one, #15, for the recon
pattern). Avoid AI-slop/TryHackMe-walkthrough-only pages except as the spine cross-check.
Aim 15-20 distinct. em-dash clean.

## Scrape resolution (2026-11-29)
10 source files saved (01-06, 08, 11, 12, 16). Coverage 15-20+ distinct.
- Spine: 01 PortSwigger (6 labs = the bypass ladder: simple, absolute, nested `....//`, superfluous-URL-decode `%2e%2e%2f`/`%252e`, start-of-path, null-byte+ext).
- LFI->RCE core: 02 HackTricks (wrappers php://filter/data/expect/input/phar/zip, filter-chain LFI2RCE, log poisoning + access-log token theft, /proc/self/environ, /proc/PID/fd, PHP session, mail, top-25 params, os.path.join absolute-path trick, Java dir-listing), 04 bblabs (filter-bypass table, phar deser, SSH auth.log poisoning, Node path-normalization desync, avatar+include, non-PHP stacks), 03 Lashin (php://filter base64/zlib + filter-chain, log poisoning), 05 infosecwriteups (PHP session poisoning + log + wrapper chaining), 06 Wordfence (WP plugin/theme LFI sinks, wp-config via php://filter).
- Payload/encoding reference: 08 (PATT/OWASP encodings, interesting files Linux/Windows/cloud, prove-and-stop).
- Write-side twin: 16 Zip-Slip (archive-extraction traversal -> arbitrary write -> RCE).
- Real-world disclosed: 11 GitLab #827052 $19k (vakzz, UploadsRewriter file-COPY traversal -> secret_key_base -> Marshal-cookie RCE), 12 Grafana CVE-2021-43798 (unauth `/public/plugins/<id>/..%2f..` arbitrary read, mass-exploited 0-day).
- NOT scraped (coverage saturated): bug-bounty-handbook ch15 (overlaps file-upload + 02/04), verylazytech/jebitok/abdelaala (overlap), curl file:// #3445174 + Lichess #3181066 (folded as report-corpus refs - same primitive), theindiannetwork $700 (thin). Backfill if a gap surfaces.
- CVE/report corpus: GitLab #827052, Grafana CVE-2021-43798, curl file:// #3445174, Lichess #3181066, Apache CVE-2021-41773/42013 (path-normalization traversal->RCE), tarfile CVE-2007-4559 (zip-slip class).
