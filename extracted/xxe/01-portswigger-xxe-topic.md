# Extracted: PortSwigger XXE topic
Source: 01-portswigger-xxe-topic.md | https://portswigger.net/web-security/xxe

- Vuln type / sub-variant: XXE core taxonomy - file retrieval, SSRF, blind (OOB + error-based), XInclude, file upload, content-type pivot.
- Target type: any app parsing XML server-side via a standard parser/platform API.
- Recon signal: normal traffic contains XML bodies; OR an endpoint tolerates a reformatted XML body (content-type switch); OR user data gets embedded into a server-side XML doc (XInclude).
- Root cause: XML spec supports external entities + DTDs; standard parsers enable them by default even when unused.
- Exploitation steps: (file read) add DOCTYPE defining `<!ENTITY xxe SYSTEM "file:///etc/passwd">`, reference `&xxe;` in a data value reflected in the response; test each data node individually. (SSRF) `<!ENTITY xxe SYSTEM "http://internal/">`. (XInclude) `<xi:include parse="text" href="file:///etc/passwd"/>` in any single data value - no DOCTYPE needed.
- Bypasses: XML escape sequences / XML encoding to obfuscate past weak defenses; content-type reformatting to reach hidden surface.
- Impact: file read, SSRF (two-way if reflected, else blind), server/back-end compromise.
- Bounty: n/a (reference).
- Lesson: XXE surface hides in file uploads (SVG/DOCX) and any endpoint that will parse an XML body; test every data node, and try XInclude when you don't control the whole document.
