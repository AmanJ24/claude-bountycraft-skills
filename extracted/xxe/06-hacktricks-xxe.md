# Extracted: HackTricks XXE
Source: 06-hacktricks-xxe.md | https://hacktricks.wiki/en/pentesting-web/xxe-xee-xml-external-entity.html

- Vuln type / sub-variant: jar: protocol file-access + upload-hold trick (Java), RSS/Atom feed XXE, system-DTD error-based, wrapper/scheme survey.
- Target type: Java apps parsing XML (jar:/netdoc: schemes), RSS/Atom processors, office/PDF/SVG parsers.
- Recon signal: product is Java; endpoint accepts feeds (RSS/Atom) or archive URLs.
- Root cause: Java XML stack resolves jar:/netdoc:; external entities enabled.
- Exploitation steps: `jar:file:///var/x.zip!/file.txt` or `jar:https://host/x.zip!/file.txt` reads files inside archives; when fetching a remote jar: keep the HTTP connection open (slow_http_server.py / slowserver.jar) so the downloaded archive stays in /tmp under attacker control -> write a controlled file to the server fs; RSS: `<!ENTITY xxe SYSTEM "file:///etc/passwd">` referenced in `<title>`.
- Bypasses: system-DTD reuse (fontconfig) for error-based when OOB blocked.
- Impact: file read, controlled file write-to-disk (jar: hold), OOB/error exfil.
- Bounty: n/a (reference).
- Lesson: on Java targets, jar: and netdoc: are extra primitives - jar: can even land an attacker-controlled file on disk by stalling the download, bridging XXE toward other file-based exploits.
