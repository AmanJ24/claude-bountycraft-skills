# XXE extracted notes - tag index

## By sub-variant
- classic in-band file read: 01, 03, 05, 11, 15
- SSRF (incl. IMDS/cloud metadata): 01, 03, 04, 11, 12, 17, 19
- blind OOB exfil (external DTD + parameter entities): 02, 03, 05, 08, 11
- error-based (remote DTD): 02, 03, 05, 11
- error-based local-DTD reuse: 02, 03, 05, 11 (Linux fontconfig / Windows cim20 / WebSphere sip-app)
- DoS (Billion Laughs / Quadratic / Parameter Laughs): 04, 05, 11
- XInclude (DOCTYPE-restricted): 01, 03, 05, 11
- file upload (SVG/DOCX/XLSX/PPTX): 03, 05, 13
- content-type pivot (JSON->XML): 01, 03, 04, 05, 11
- SAML / SOAP / RSS surfaces: 05, 06, 12, 19
- second-order / stored: 03, 04
- RCE escalation: 03 (expect/phar/Java-deser), 04 (expect/phar), 06 (jar: file-write), 12 (XMLDecoder/Axis/XSLT), 17 (Axis deploy)

## By protocol / scheme
- file:// : all
- http/https (SSRF/OOB): 01,02,03,04,08,11,12,17,19
- ftp (large/multiline exfil): 02, 05, 11
- php://filter, expect://, phar:// : 03, 04, 05
- jar: / netdoc: / data: (Java): 05, 06, 11, 12
- gopher / dict : 04, 12

## By bypass
- UTF-16 / UTF-7 charset: 03, 04, 05, 11
- HTML/char-entity encode path: 03
- CDATA-wrap (forbidden chars): 11
- parameter-entity indirection (strip `&`): 02, 04, 11
- external-DTD indirection (strip file://): 04
- attribute-value injection (WFC bypass): 11

## By parser / stack (default-safety)
- Java JAXP (DocumentBuilderFactory/SAX/StAX/XMLDecoder/XSLT): 07, 11, 12, 17
- .NET (4.5.2 threshold): 07
- PHP libxml (LIBXML_NOENT/DTDLOAD): 03, 04, 07
- Python lxml/defusedxml/Expat: 07, 13
- libxml2 (>=2.9 safe): 07

## CVE index
- CVE-2017-3548 PeopleSoft XXE->RCE: 17
- CVE-2017-10271 WebLogic XMLDecoder: 12
- CVE-2018-11788 Apache Karaf: 05
- CVE-2020-10799 svglib/lxml: 13
- CVE-2021-33813 JDOM, CVE-2021-34429 Jetty XInclude: 12
- CVE-2021-3541 libxml2 Parameter Laughs: 11
- CVE-2023-34034 / CVE-2024-22257 Spring Security SAML: 12, 19
- CVE-2025-27136 LocalS3 DocumentBuilderFactory: 12
- CVE-2026-29924 Grav SVG, CVE-2026-58400/63219 GeoNetwork Saxon-XSLT: 12
- CVE-2019-8986 TIBCO JasperReports SOAP XXE: 05

## Real-world disclosed reports
- 15 drchrono (C-CDA import -> file read, $500)
- 17 DoD PeopleSoft (CVE-2017-3548, XXE->SSRF->Axis->RCE)
- 19 Ping Identity (SAML metadata import -> SSRF, $450)
- (via 12) Honoki blind-XXE->root-read; Detectify Google prod (via 05); Uber (via 05)

## Prevention: 07 (per-parser), 08, 03, 13
