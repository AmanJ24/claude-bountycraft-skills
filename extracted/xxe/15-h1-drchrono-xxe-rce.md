# Extracted: H1 #55431 drchrono XXE
Source: 15-h1-drchrono-xxe-rce.md | https://hackerone.com/reports/55431

- Vuln type / sub-variant: classic in-band XXE file read via domain-specific XML import (HL7 C-CDA).
- Target type: healthcare EHR; "Update patient (via C-CDA XML)" import with a "Preview" of parsed content.
- Recon signal: an import feature that lets you download the app's own XML template, edit, re-upload, and shows a rendered Preview (ready-made reflection channel).
- Root cause: C-CDA XML parsed server-side with external-entity resolution; parsed content reflected into the preview.
- Exploitation steps: download template AXAX000001.xml -> add DOCTYPE + `<!ENTITY xxe SYSTEM "file:///etc/passwd">` -> Preview shows /etc/passwd.
- Bypasses: none needed.
- Impact: arbitrary file read ("any file or any command"); titled XXE->RCE. Fixed within a week.
- Bounty: $500 (raised from lower; weakness Code Injection).
- Lesson: domain-specific XML import formats (C-CDA, GPX, KML, SAML, OOXML) are prime, under-tested XXE surface; a "Preview" of parsed input is an instant in-band channel; weaponize the app's own downloadable template.
