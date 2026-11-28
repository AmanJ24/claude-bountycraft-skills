# Extracted: OPSWAT SVG XXE (CVE-2020-10799)
Source: 13-opswat-svg-xxe.md | https://www.opswat.com/blog/svg-unveiled-understanding-xxe-vulnerabilities-and-defending-your-codebase

- Vuln type / sub-variant: XXE via SVG upload processed server-side; dependency-introduced (lxml default).
- Target type: SVG->PNG/PDF conversion, thumbnail/rasterize, metadata extraction services (svglib case study).
- Recon signal: app accepts image uploads and does server-side SVG processing/conversion even when "only images" expected.
- Root cause: svglib <=0.9.3 parses SVG with lxml XMLParser using DEFAULT config, where `resolve_entities=True` -> external entities resolved. Vulnerability lives in the dependency, not first-party code.
- Exploitation steps: upload SVG with DOCTYPE + `<!ENTITY xxe SYSTEM "file:///etc/passwd">` referenced in `<text>&xxe;</text>`; converter renders file contents into output; URL entity -> SSRF.
- Bypasses: n/a (default-unsafe).
- Impact: file disclosure, SSRF, potential RCE per environment.
- Bounty: n/a (CVE-2020-10799).
- Lesson: SVG is XML - any server-side SVG handling is XXE surface; the bug is frequently in a transitive dependency with a default-unsafe parser config (lxml resolve_entities). Track SBOM/CVEs; sanitize/CDR uploaded files; set lxml resolve_entities=False + no_network=True + reject DTDs.
