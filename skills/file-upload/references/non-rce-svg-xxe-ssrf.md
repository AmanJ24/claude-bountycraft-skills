# When RCE is blocked: SVG/HTML XSS, XXE, SSRF, filename injection, server-side processing

Distilled from notes 01, 03, 08. Paraphrased. Insecure uploads still have impact without a web shell.

## Stored XSS via SVG / HTML (note 03, 08)
If the app accepts SVG or HTML and serves it SAME-ORIGIN with an active content-type (`image/svg+xml` or `text/html`), embedded script runs in the app origin when another user views it.
```
<?xml version="1.0" standalone="no"?>
<svg version="1.1" xmlns="http://www.w3.org/2000/svg">
  <script type="text/javascript">alert(document.domain);</script>
</svg>
```
CRITICAL: only fires if served SAME-ORIGIN. A separate sandbox domain / CDN, or `Content-Type: text/plain` / `Content-Disposition: attachment`, neutralizes it.
Also: **filename injection** - `filename=<script>alert(document.domain)</script>.png` if the filename is reflected unencoded on a page.

## XXE via uploaded XML-based files (cross-ref xxe skill)
SVG, DOCX/XLSX/PPTX, and other XML formats parsed server-side -> XXE.
```
<?xml version="1.0" standalone="yes"?>
<!DOCTYPE test [ <!ENTITY xxe SYSTEM "file:///etc/hostname" > ]>
<svg xmlns="http://www.w3.org/2000/svg"><text x="0" y="16">&xxe;</text></svg>
```
Upload -> view the rendered SVG -> /etc/hostname shown. If blind, pivot to OOB XXE / SSRF-via-XXE (see the `xxe` skill). Office-format and SOAP/XML upload endpoints are the same surface. (Starbucks note 11: removing the type filter let docx/xls/csv through -> XXE.)

## SSRF via SVG / HTML
```
<body><iframe src="http://169.254.169.254/latest/meta-data/"></iframe></body>
```
Or SVG `<image xlink:href="http://internal/">`. If the server renders/rasterizes the file (thumbnail), it fetches the URL -> SSRF to internal/metadata (see the `ssrf` skill).

## Server-side processing RCE (cross-ref os-command-injection)
If the upload is parsed by a vulnerable library: ImageMagick/GraphicsMagick (ImageTragick CVE-2016-3714; Ghostscript PS/EPS delegate CVE-2017-8291 - a crafted `image.gif` that's actually PostScript), LibreOffice, ffmpeg. The malicious FILE CONTENT drives a delegate -> RCE even when extension/upload validation passes. (os-command-injection skill #16 Basecamp is exactly this.)

## Overwrite / DoS / source disclosure
`../` filename overwrites a critical file; no size limit -> disk-fill DoS; an executable file served as text (wrong handler) leaks source; a verbose response discloses the storage path.

## Methodology
Don't stop at "SVG uploads" - test, in order: stored XSS (same-origin?), XXE (file read -> SSRF/OOB), SSRF (metadata), server-side-processing RCE (ImageMagick/Ghostscript), overwrite/traversal. A low-impact SVG XSS can often be escalated to XXE/SSRF on the same endpoint.
