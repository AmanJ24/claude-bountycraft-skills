# Extracted: web-in-security (RUB) DTD Cheat Sheet
Source: 11-web-in-security-dtd-cheat-sheet.md | https://web-in-security.blogspot.com/2016/03/xxe-cheat-sheet.html

- Vuln type / sub-variant: the authoritative DTD-attack taxonomy - DoS, classic, evolved (CDATA-wrap, attribute-value, error-based, local-DTD), OOB (http/ftp/schema), SSRF, XInclude, XSLT, JSON pivot.
- Target type: all XML-based services; parser evaluation companion.
- Recon signal: entity-support test (nested a0/a1/a2 slows parsing = insecure).
- Root cause: DTD processing enabled.
- Exploitation steps: classic `/sys/power/image_size` (safe one-line test file); CDATA-wrap (Morgan) external DTD `%start="<![CDATA["`/`%goodies SYSTEM file`/`%end="]]>"`/`%all` to read files containing `<`/`&`; attribute-value injection (Yunusov) bypasses WFC:No-External-Entity-References via `<data attrib='&internal;'/>`; error-based param entities (Sharoglazov); local-DTD reuse (e.g. WebSphere sip-app_1_0.dtd redefine %condition); OOB via FTP (Novikov) reads arbitrary-length files; SchemaEntity via xsi:schemaLocation/noNamespaceSchemaLocation/XInclude; XSLT `document('/file')`.
- Bypasses: UTF-16/UTF-7 (iconv); netdoc: (Java); CDATA-wrap for forbidden chars; FTP for length.
- Impact: DoS, file read, SSRF, OOB exfil.
- Bounty: n/a (academic reference).
- Lesson: classic XXE breaks on files containing `<`/`&` (XML forbidden chars) -> wrap in CDATA or base64; parameter-entity nesting is prohibited in internal subsets but allowed in external DTDs -> that's why OOB/error chains need an external (or on-disk local) DTD. Parser-evaluation study = which parsers are vulnerable to which vector.
