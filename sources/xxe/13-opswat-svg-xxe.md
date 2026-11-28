# OPSWAT - SVG Unveiled: Understanding XXE Vulnerabilities (Luan Pham, 2024-06-25)
Source: https://www.opswat.com/blog/svg-unveiled-understanding-xxe-vulnerabilities-and-defending-your-codebase
Scraped: 2026-11-29

## SVG as XXE vector
SVG (Scalable Vector Graphics) describes 2D vector graphics in XML. Image files are treated as "safe" and processed without security awareness, but SVG's XML nature exposes XXE (and XSS). Unlike XSS (client-side), SVG XXE hits the SERVER side (file read, SSRF). Triggered wherever SVG is parsed server-side: thumbnail/preview generation, format conversion (SVG->PNG/PDF), metadata extraction.

## Case study: CVE-2020-10799 (svglib <= 0.9.3)
- svglib = pure-Python SVG -> PNG/JPG/PDF converter (uses ReportLab). It parses the SVG as XML on load.
- Root cause: svglib used the **lxml** package with DEFAULT config. lxml's XMLParser has `resolve_entities=True` by DEFAULT -> external entities resolved.
- Exploit: feed a malicious SVG (DOCTYPE + external entity file:///etc/passwd referenced in `<text>`) to an SVG->PNG conversion service -> file disclosure; URL entity -> SSRF.
- A vulnerable third-party library silently introduces XXE into any app that depends on it (supply-chain dependency risk; dependencies not transparent).

## Remediation
- Insecure XML parsing in the library/dependency is the root cause. Patch/upgrade svglib; configure lxml XMLParser with resolve_entities=False, no_network=True, and reject DTDs.
- Defense in depth: sanitize/reconstruct uploaded image files (CDR) before feeding to a converter to strip the payload.
- Track third-party library CVEs (SBOM) - XXE often arrives via a dependency's default-unsafe parser config, not your own code.

## Lesson / pattern
SVG upload + any server-side SVG processing (convert/thumbnail/rasterize) = XXE surface even when the app "only accepts images". The bug frequently lives in a dependency (lxml resolve_entities default True historically) rather than first-party code.
