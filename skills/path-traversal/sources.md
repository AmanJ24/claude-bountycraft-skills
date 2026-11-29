# Sources: Path Traversal / LFI skill

10 source files (covering 15-20+ distinct sources/techniques) distilled into `extracted/path-traversal/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/path-traversal/`. Paraphrased, never copied; only citation lines and short payload snippets overlap source text.

Scope: directory traversal (arbitrary file read) + LFI (path reaches include/require -> code exec) + LFI->RCE escalations (wrappers, filter-chain, log/session/environ/mail poisoning, uploaded-metadata) + read->secret->deserialization/cookie RCE pivot + Zip-Slip (write-side archive-extraction traversal). Cross-refs: file-upload (mirror write->RCE), insecure-deserialization (phar + secret_key_base cookie), ssrf (file://), xxe (file://), os-command-injection (web-shell payload).

## References and methodology

| # | Title | Author / Org | URL | Role |
|---|-------|--------------|-----|------|
| 01 | Path traversal (topic + 6 labs) | PortSwigger Web Security Academy | https://portswigger.net/web-security/file-path-traversal | spine: the read bypass ladder (simple/absolute/nested/url-decode/start-of-path/null-byte) |
| 02 | File Inclusion / LFI | HackTricks | https://hacktricks.wiki/en/pentesting-web/file-inclusion/ | wrappers, filter-chain LFI2RCE, log/session/environ/mail poisoning, top-25 params, lang quirks |
| 03 | Local File Inclusion to RCE | Mostafa Lashin | https://medium.com/@lashin0x/local-file-inclusion-to-remote-code-execution-rce-bea0ec06342a | php://filter base64/zlib + filter-chain + log poisoning |
| 04 | LFI: payloads, filter bypass, log poisoning and RCE | Gorka El Bochi (BBLabs) | https://bblabs.es/en/academy/basico/lfi-explotacion-completa | filter-bypass table, phar deser, SSH-log poisoning, Node path-desync, non-PHP stacks |
| 05 | File Inclusion: Dot-Dot-Slash to RCE via PHP Sessions, Log Poisoning, Wrapper Chaining | infosecwriteups | https://infosecwriteups.com/exploiting-file-inclusion-from-dot-dot-slash-to-rce-using-php-sessions-log-poisoning-and-4db1bdf8ad77 | PHP session-file poisoning (most reliable write-then-include) |
| 06 | How to Find LFI in WordPress Plugins and Themes | Wordfence (2025) | https://www.wordfence.com/blog/2025/10/how-to-find-local-file-inclusion-lfi-vulnerabilities-in-wordpress-plugins-and-themes/ | LFI source-review sinks, wp-config via php://filter, CMS recurrence |
| 08 | Directory Traversal / Path Traversal payloads + interesting files | PayloadsAllTheThings / OWASP | https://swisskyrepo.github.io/PayloadsAllTheThings/Directory%20Traversal/ ; https://owasp.org/www-community/attacks/Path_Traversal | encoding reference + target-file list (Linux/Windows/cloud) + prove-and-stop |
| 16 | Zip Slip | Snyk research | https://security.snyk.io/research/zip-slip-vulnerability | write-side archive-extraction traversal -> RCE |

## Disclosed / real-world findings

| # | Title | Target | URL | Outcome |
|---|-------|--------|-----|---------|
| 11 | Arbitrary file read via UploadsRewriter | GitLab (vakzz / William Bowling) | https://hackerone.com/reports/827052 | file-copy traversal -> read secret_key_base -> forged Marshal cookie -> RCE; **$20,000**, Critical |
| 12 | Grafana 8.x path traversal / local file read | MTN Group (malagham) / CVE-2021-43798 | https://hackerone.com/reports/1427086 | unauth `/public/plugins/<id>/..%2f..` arbitrary read (defaults.ini, grafana.db); mass-exploited Dec-2021 0-day |

## CVE / report corpus
GitLab #827052, Grafana CVE-2021-43798, curl file:// #3445174, Lichess #3181066, Apache CVE-2021-41773 / CVE-2021-42013 (path-normalization traversal -> read/RCE), tarfile CVE-2007-4559 (zip-slip class).

## Extracted notes
Each source has a structured note in `extracted/path-traversal/NN-*.md` (tags + corpus in `extracted/path-traversal/_tags.md`). Candidate list, filter rationale, scrape resolution in `sources/path-traversal/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
bug-bounty-handbook ch15 (overlaps file-upload + 02/04), verylazytech/jebitok/abdelaala LFI posts (overlap), theindiannetwork $700 (thin recon example). curl file:// and Lichess folded as report-corpus refs (same primitive).
