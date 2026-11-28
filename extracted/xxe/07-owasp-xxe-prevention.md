# Extracted: OWASP XXE Prevention Cheat Sheet
Source: 07-owasp-xxe-prevention.md | https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html

- Vuln type / sub-variant: prevention + per-parser default-safety map (CWE-611). Attacker value = knowing which parsers/versions are vulnerable by default.
- Target type: Java (JAXP), .NET, PHP, Python, C/C++ libxml2, iOS, ColdFusion.
- Recon signal (defender->attacker inversion): parser/version fingerprint tells you likely default behavior.
- Root cause: parser supports dangerous features app doesn't need.
- Key facts: libxml2 >=2.9 XXE off by default (iOS<=6 ships <2.9 = vulnerable). .NET threshold 4.5.2: XmlDocument/XmlTextReader/XPathNavigator UNSAFE below it; XmlReader/XmlNodeReader/XmlDictionaryReader safe; LINQ XDocument/XElement safe. ASP.NET needs httpRuntime targetFramework>=4.5.2 (effective = min(build, httpRuntime)). PHP libxml>=2.9 off by default; danger if LIBXML_NOENT/DTDLOAD/DTDVALID enabled. Python use defusedxml, forbid_dtd. Java: disallow-doctype-decl + FEATURE_SECURE_PROCESSING; StAX external-entity default UNSPECIFIED; setExpandEntityReferences(false) is NOT sufficient; XMLDecoder never on untrusted input (deser RCE); XSLT/schema load resources independently (ACCESS_EXTERNAL_* "").
- Bypasses: n/a (defense).
- Impact: n/a.
- Bounty: n/a.
- Lesson: fingerprint the stack - old .NET (<4.5.2), libxml2<2.9, LIBXML_NOENT PHP, and default StAX are vulnerable-by-default; a resolver/secure-processing config that's partial (e.g. only setExpandEntityReferences) still leaks. Detection via Semgrep rules (documentbuilderfactory-disallow-doctype-decl-missing etc).
