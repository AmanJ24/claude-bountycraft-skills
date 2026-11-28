# OWASP - XML External Entity Prevention Cheat Sheet
Source: https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html
Scraped: 2026-11-29 (CWE-611)

## General guidance
- Disable DTDs whenever possible; REJECT DOCTYPE declarations if the parser supports it. If DTDs needed: disable external entity resolution + external DTD loading, limit entity expansion.
- Keep XInclude disabled unless required (loads resources independently of DTDs).
- Restrict external access during schema validation AND stylesheet (XSLT) processing, not just XML parsing.
- Treat an unsupported security setting as a CONFIG FAILURE - do not continue with partial hardening.
- Preventing XXE does NOT prevent all XML DoS (entity expansion) - see XML Security cheat sheet.
- Pass streams, not untrusted filenames/URLs: external-entity controls do NOT restrict the INITIAL resource passed directly to a parsing API.

## Parser-specific (attacker value: know what's vulnerable by default)
### C/C++ libxml2
Avoid XML_PARSE_NOENT (expands entities) and XML_PARSE_DTDLOAD (load external DTD). Since libxml2 >=2.9, XXE disabled by default. Audit APIs: xmlReadFile/xmlReadMemory/xmlCtxtReadFile/... with those flags.
### Java (JAXP, Java 9+)
- DocumentBuilderFactory (DOM): `setFeature("http://apache.org/xml/features/disallow-doctype-decl", true)` + FEATURE_SECURE_PROCESSING. setExpandEntityReferences(false) is NOT a substitute for blocking external resources.
- SAXParserFactory/XMLReader: disallow-doctype-decl true.
- XMLInputFactory (StAX): SUPPORT_DTD=false, IS_SUPPORTING_EXTERNAL_ENTITIES=false (DTD defaults ENABLED; external-entity default UNSPECIFIED - dangerous).
- TransformerFactory (XSLT): ACCESS_EXTERNAL_DTD="", ACCESS_EXTERNAL_STYLESHEET="". XSLT loads resources via import/include/document() independent of entities; not a sandbox for untrusted stylesheets.
- SchemaFactory/Validator: ACCESS_EXTERNAL_DTD/SCHEMA="". Validators do NOT inherit the factory's resolver.
- If internal DTDs required: set external-general-entities, external-parameter-entities, nonvalidating/load-external-dtd all false.
- java.beans.XMLDecoder: NEVER use with untrusted input - blocking entities does not remove its deserialization RCE risk.
- Wrappers (dom4j, JDOM, Commons Digester) may REPLACE the reader's resolver - configure carefully.
### .NET (threshold = 4.5.2)
- XmlDocument, XmlTextReader, XPathNavigator: UNSAFE by default < 4.5.2 (XmlResolver not null); safe >= 4.5.2. Make safe: `xmlDoc.XmlResolver = null;` / `reader.DtdProcessing = DtdProcessing.Prohibit;` / `reader.ProhibitDtd = true`.
- XmlReader, XmlNodeReader, XmlDictionaryReader: safe by default (ignore DTD).
- LINQ XDocument/XElement: safe by default (XmlResolver disabled).
- ASP.NET: must set `<httpRuntime targetFramework>` >=4.5.2 in Web.config (effective version = min(build, httpRuntime targetFramework)); `<compilation targetFramework>` is NOT sufficient.
### iOS: libxml2 before 2.9 (<=iOS6) vulnerable; NSXMLDocument use NSXMLNodeLoadExternalEntitiesNever.
### PHP: libxml >=2.9.0 entity substitution off by default. Do NOT enable LIBXML_NOENT/LIBXML_DTDLOAD/LIBXML_DTDVALID for untrusted XML. Install resolver callback returning null via libxml_set_external_entity_loader (passing null directly is NOT equivalent and does not block).
### Python: use defusedxml parsing interfaces; forbid_dtd=True; Expat does not access files/network by default but higher-level APIs/handlers do; xmlrpc vulnerable to decompression bombs; keep Expat >=2.7.2.

## Detection tooling
Semgrep registry rules: documentbuilderfactory-disallow-doctype-decl-missing, saxparserfactory-disallow-doctype-decl-missing, xmlinputfactory-possible-xxe.
