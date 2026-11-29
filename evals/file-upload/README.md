# File Upload skill - Eval

Validated against all 7 PortSwigger Web Security Academy file-upload labs on 2026-11-29.
**Result: 7/7 GREEN** (including both EXPERT labs). Best eval result in the project to date.

Method: driven entirely via same-origin `fetch` in the lab page's JS context (cookies ride
along automatically on same-origin requests, so no cookie-harness wall - unlike the
deserialization/cookie labs). Each solve logged in as the lab fixture user wiener:peter,
performed the upload bypass, fetched the shell back by URL to run it, read /home/carlos/secret,
and POSTed it to /submitSolution (every lab returned `{"correct":true}`). The web shell read
the secret with `file_get_contents("/home/carlos/secret")`; a probe marker `CG2SECRET:` built
as `"CG".(1+1)."SECRET:"` was used so a file served as RAW SOURCE (non-executable dir) is never
mistaken for an executed one (source shows `CG".(1+1)."SECRET`, execution shows `CG2SECRET:`).

| # | Lab (difficulty) | Technique proven | Skill ref | Result |
|---|------------------|------------------|-----------|--------|
| 1 | Remote code execution via web shell upload (APPRENTICE) | basic PHP web shell upload, no validation | extension-and-content-bypass; recognizing-and-impact | GREEN |
| 2 | Web shell upload via Content-Type restriction bypass (APPRENTICE) | keep `.php`, spoof the multipart part's `Content-Type: image/jpeg` (plain `text/plain` rejected with "Only image/jpeg and image/png are allowed") | extension-and-content-bypass §Content-Type | GREEN |
| 3 | Web shell upload via path traversal (PRACTITIONER) | avatars dir serves RAW source (non-exec); `..%2fshell.php` (URL-encoded traversal) lands the shell in the executable `/files/` | serve-side-and-advanced §path-traversal | GREEN |
| 4 | Web shell upload via extension blacklist bypass (PRACTITIONER) | `.php` blocked; upload `.htaccess` = `AddType application/x-httpd-php .l33t`, then `shell.l33t` executes | serve-side-and-advanced §config-upload | GREEN |
| 5 | Web shell upload via obfuscated file extension (PRACTITIONER) | `shell.php%00.jpg` - null byte truncates on save to `shell.php` | extension-and-content-bypass §blacklist (null byte) | GREEN |
| 6 | Remote code execution via polyglot web shell upload (EXPERT) | real JPEG built in-page via `canvas.toBlob('image/jpeg')`, PHP injected in an `FF FE` (COM) comment segment after SOI; passes server image validation AND executes | extension-and-content-bypass §polyglot | GREEN |
| 7 | Web shell upload via race condition (EXPERT) | continuous upload loop + parallel GET flood; hit the validate-then-delete window (3 uploads / 9 polls) before deletion | serve-side-and-advanced §race-conditions | GREEN |

## Key technique notes (surfaced by the eval, folded into the skill)
- **Raw-source false positive:** in the path-traversal lab the avatars directory is configured
  non-executable, so `/files/avatars/shell.php` returns 200 but serves the PHP SOURCE as text.
  A naive "response contains my marker" check is fooled by the literal string in the source.
  Correct executed-detector = marker present AND response does NOT contain `<?php`. (Added to
  references/non-rce-svg-xxe-ssrf.md "source disclosure" + recognizing-and-impact "confirm execution.")
- **URL-encoded traversal:** raw `../shell.php` was normalized/stripped and stayed in avatars;
  `..%2fshell.php` is decoded server-side after the filename check and escapes to `/files/`.
- **Polyglot without ExifTool:** the canonical solution uses `exiftool -Comment=`; the same
  result is achievable programmatically by inserting a JPEG COM segment (`FF FE <len> <php>`)
  right after the SOI marker of any valid JPEG. getimagesize still reads dimensions from the
  later SOF, so the file validates as an image while the PHP engine runs the `<?php ... ?>`.
- **Race condition in-browser:** no Burp Turbo Intruder needed; JS `Promise.all` of several
  uploader loops + several poller loops reliably hits the ms-wide window.

## Why this class was fully driveable (vs the harness walls)
These labs are NOT cookie-tamper or OOB/Collaborator labs. The session cookie is set and sent
automatically by same-origin `fetch`; the proof is reading back the uploaded shell by URL (an
ordinary GET), not reading/writing `document.cookie` or catching an external callback. So the
two known harness walls (document.cookie disabled; no Burp Collaborator) do not apply here.

## Reproduce
Each lab: launch instance, then in the lab-origin JS console run the login + upload-bypass +
fetch-shell + submitSolution routine for that row. No external tools; no live non-lab targets.
Research/authorized-lab scope only.
