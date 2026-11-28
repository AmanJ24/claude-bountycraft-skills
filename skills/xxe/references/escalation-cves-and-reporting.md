# Escalation, CVEs, prevention, and reporting

Distilled from notes 03, 04, 06, 07, 12, 13, 15, 17, 19. Paraphrased. Turning a file read into real impact, the CVE corpus, per-parser prevention, and how to write it up.

## Escalation to RCE
XXE itself is file read / SSRF; RCE needs a secondary sink.
- **PHP `expect://`** (if expect module enabled): `<!ENTITY xxe SYSTEM "expect://id">` -> command output (note 03, 04). Simplest route.
- **PHP `phar://`**: read inside a PHAR and trigger phar-metadata unserialize -> deserialization RCE if a gadget chain exists (note 04).
- **Java `jar:` write primitive** (note 06): fetching a remote `jar:` stores the archive in /tmp; stalling the HTTP response keeps it there under attacker control -> write a controlled file to disk, bridging to upload/deserialization exploits.
- **Java `XMLDecoder`** (note 07, 12): never safe on untrusted input - it deserializes arbitrary objects (CVE-2017-10271 WebLogic wls-wsat). Disabling entities does not remove the risk.
- **Internal admin service deploy** (note 17): XXE->SSRF to a localhost-bound Apache Axis `AdminService`; a URL-encoded wsdd deployment in a `DOCTYPE PUBLIC` identifier deploys an arbitrary service -> RCE (CVE-2017-3548 PeopleSoft).
- **XSLT** (note 12): user-supplied/uploaded stylesheets run `document()` (file read/SSRF) and, with a permissive processor (Saxon-HE/PE/EE extension functions, Xalan extension namespace), reflective Java / file I/O / process exec (GeoNetwork CVE-2026-58400 + addFormatter auth-bypass CVE-2026-63219). Processor config IS the security boundary.
- **Credential-chain (no direct RCE needed)**: read `/proc/self/environ` or a config file -> leak a service credential/token -> hit a privileged endpoint (Honoki blind-XXE -> root file read, note 12). A "boring" file read is often step 1.
- **SMB hash capture** (Windows, note 12): `file://attacker/share` triggers NTLM auth -> relay/crack.

## CVE corpus (fingerprint -> reuse PoC)
| CVE | Product | Note |
|---|---|---|
| CVE-2017-3548 | Oracle PeopleSoft | XXE->SSRF->Axis deploy->RCE (note 17) |
| CVE-2017-10271 | Oracle WebLogic | wls-wsat XMLDecoder unauth RCE |
| CVE-2018-11788 | Apache Karaf <=4.2.1/4.1.6 | XXE in features file (note 05) |
| CVE-2019-8986 | TIBCO JasperReports | SOAP XXE (note 05) |
| CVE-2020-10799 | svglib <=0.9.3 / lxml | SVG upload, resolve_entities default True (note 13) |
| CVE-2021-33813 | JDOM | SAXBuilder external DTD |
| CVE-2021-34429 | Eclipse Jetty | XML file list via XInclude |
| CVE-2021-3541 | libxml2 | Parameter Laughs DoS |
| CVE-2023-34034 / CVE-2024-22257 | Spring Security | SAML XXE (pre-signature / signature) |
| CVE-2025-27136 | LocalS3 | DocumentBuilderFactory default -> unauth file read |
| CVE-2026-29924 | Grav CMS <=1.7.x | admin SVG upload -> XXE file read + SSRF |
| CVE-2026-58400/63219 | GeoNetwork | unauth upload -> permissive Saxon XSLT -> RCE |
| (chain) | Xerox FreeFlow Core | JMF :4004 DOCTYPE -> SSRF+traversal -> RCE |

## Prevention (per-parser; note 07 = OWASP). Attacker value: knowing what's default-unsafe.
- **General:** disable DTDs (reject DOCTYPE) if possible; else disable external general + parameter entities AND external DTD loading, limit entity expansion. Keep XInclude disabled. Restrict external access in XSLT/schema too. Treat an unsupported security setting as a hard failure (don't parse). Pass streams, not untrusted filenames/URLs (controls don't restrict the initial resource).
- **Java:** `dbf.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true)` + `FEATURE_SECURE_PROCESSING`. StAX: `SUPPORT_DTD=false`, `IS_SUPPORTING_EXTERNAL_ENTITIES=false` (external-entity default is UNSPECIFIED). `setExpandEntityReferences(false)` is NOT sufficient. XMLDecoder never on untrusted input. XSLT/Schema: `ACCESS_EXTERNAL_DTD`/`ACCESS_EXTERNAL_STYLESHEET`/`ACCESS_EXTERNAL_SCHEMA=""`.
- **.NET:** threshold 4.5.2. `XmlDocument`/`XmlTextReader`/`XPathNavigator` unsafe below it (set `XmlResolver=null` / `DtdProcessing.Prohibit`); `XmlReader`/`XmlNodeReader`/`XmlDictionaryReader` + LINQ `XDocument`/`XElement` safe. ASP.NET needs `httpRuntime targetFramework>=4.5.2` (effective = min(build, httpRuntime)).
- **PHP:** libxml>=2.9 off by default; danger if `LIBXML_NOENT`/`LIBXML_DTDLOAD`/`LIBXML_DTDVALID` enabled. Install `libxml_set_external_entity_loader(fn()=>null)` (passing null directly is NOT equivalent).
- **Python:** use `defusedxml`; `forbid_dtd=True`; keep Expat >=2.7.2; xmlrpc = decompression-bomb risk.
- **libxml2/C:** avoid `XML_PARSE_NOENT` + `XML_PARSE_DTDLOAD`. **iOS <=6** ships libxml2 <2.9 (vulnerable); `NSXMLDocument` use `NSXMLNodeLoadExternalEntitiesNever`.
- **Detection:** Semgrep rules `documentbuilderfactory-disallow-doctype-decl-missing`, `saxparserfactory-disallow-doctype-decl-missing`, `xmlinputfactory-possible-xxe`.

## Reporting
1. **Surface + channel:** where the XML is parsed (declared XML / content-type pivot / SVG-DOCX upload / SAML / XInclude) and how you read the result (reflected node / OOB callback / error message).
2. **Minimal safe proof:** read `/etc/hostname` or a bounded file, or one OOB callback to your host. Never a full `/etc/passwd` dump, never DoS, never OS commands outside an authorized engagement.
3. **Escalation + impact:** file read -> SSRF (name the internal target: IMDS/metadata, localhost admin) -> RCE route if reachable (expect/phar/XMLDecoder/Axis/XSLT) or credential chain (`/proc/self/environ` -> token -> privileged endpoint). State blast radius.
4. **Reproduction detail:** parser/stack fingerprint, exact request + payload, which data node reflected / which DTD host.
5. **Fix:** the per-parser snippet above; emphasize disabling DTDs + external entities + XInclude and failing closed on unsupported settings.

## Disclosure note
"Confirming" XXE can read real server files, reach real internal infrastructure, or run code. Stay in an authorized, in-scope program; smallest proof; no DoS; never dump real user data (see `../../CLAUDE.md`). Real-world disclosed examples here (drchrono $500 file read, DoD PeopleSoft RCE, Ping Identity $450 SSRF) all used bounded, benign proofs.
