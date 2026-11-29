# Recognizing uploads, impact tiers, and how servers execute files

Distilled from notes 01, 03, 08, 11, 13. Paraphrased.

## How servers handle uploaded/static files (why execution happens)
Server parses the request path -> file extension -> MIME mapping, then:
- Non-executable type (image, static HTML) -> contents served to the client.
- Executable type (.php/.jsp/.asp) AND server configured to execute it -> runs the script, output returned.
- Executable type but NOT configured to execute -> error, OR sometimes served as plain TEXT (source disclosure).
The served file's `Content-Type` RESPONSE header reflects this mapping -> a quick tell for whether an uploaded script would execute.

## The 3 conditions for file-upload RCE (note 13)
1. A file upload mechanism exists.
2. You know the DESTINATION FOLDER (where it's stored).
3. You understand the FILENAME convention (what it's saved as).
Get #2/#3 by uploading a benign file and reading the response - a verbose response disclosing the ABSOLUTE PATH is the key enabler (without the URL you can't request the shell).

## Recon workflow
- Upload a real file of the expected type; capture: stored URL/path, filename convention (random? preserved? sanitized?), served `Content-Type`.
- Probe a RANDOM extension: accepted => blacklist; rejected => allowlist.
- Determine the validated property: does spoofing only Content-Type pass? only extension? need magic bytes? (decides the bypass).
- Determine the landing dir and whether it executes scripts; whether `filename` with `../` relocates.

## Impact tiers (highest first)
1. **RCE via web shell** - server executes the uploaded script. `<?php echo system($_GET['command']); ?>` -> `GET /x.php?command=id`. Full server control, pivot. (notes 01, 11, 13)
2. **Server-side processing RCE** - the server PARSES the upload with a vulnerable library: ImageMagick/Ghostscript (ImageTragick, PS/EPS delegate), LibreOffice, ffmpeg (cross-ref os-command-injection #16 Basecamp).
3. **XXE** - uploaded SVG/DOCX/XLSX/XML parsed server-side -> file read / SSRF (cross-ref xxe skill).
4. **Stored XSS** - SVG/HTML with `<script>` served SAME-ORIGIN with an active content-type -> runs in the app origin (note 03, 08).
5. **SSRF** - SVG/HTML with `<iframe src="http://169.254.169.254/...">` (note 03).
6. **Path traversal / overwrite** - `../` in filename writes to an unexpected location or overwrites a critical file (note 01).
7. **DoS** - no size limit -> fill disk; or a decompression/parser bomb.
8. **Source disclosure** - executable file served as text, or a verbose path-leaking response (note 11).

## Where uploads hide
Avatar/profile image, resume/CV/document/attachment (HR/job portals = classic RCE, note 11), import (CSV/XML/office), WYSIWYG/comment attachments, URL-based "fetch this file" (SSRF + race), PUT/WebDAV (probe with OPTIONS).

## Key principle
"Uploaded successfully" is only half: the file must be REQUESTABLE and land in an EXECUTABLE (or dangerously-served) context. Always confirm execution/serving, not just acceptance.
