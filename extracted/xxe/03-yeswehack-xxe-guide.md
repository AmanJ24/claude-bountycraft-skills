# Extracted: YesWeHack ultimate XXE guide
Source: 03-yeswehack-xxe-guide.md | https://www.yeswehack.com/learn-bug-bounty/xml-external-entity-guide-xxe

- Vuln type / sub-variant: full bug-bounty XXE workflow - classic, blind OOB, error-based (local+remote DTD), file-upload (DOCX/XLSX/SVG), content-type pivot, SSRF->IMDS, RCE (Java deser / phar / expect), bypasses.
- Target type: doc processors (DOCX/XLSX/PPTX ZIP-of-XML), SVG image processors, JSON APIs with content negotiation (Spring/Express), legacy SOAP, RSS/Atom.
- Recon signal: "you don't need to see `<xml>`"; canarytoken XLSX that does NOT alert = command-line parser (Apache POI/openpyxl/EPPlus) -> good XXE candidate.
- Root cause: legacy libs entities-on-by-default; explicit enabling (setFeature external-general-entities true); third-party libs enabling entities internally.
- Exploitation steps: product-import API reflects &xxe; -> file read; doc-conversion service -> host evil.dtd for OOB hostname exfil; DOCX = unzip, edit word/document.xml (DOCTYPE+entity in `<w:t>`), rezip; XLSX inject xl/workbook.xml (XXElixir); JSON endpoint switch Content-Type to application/xml; AWS EC2 -> 169.254.169.254/latest/meta-data/iam/security-credentials/<role> for temp creds.
- Bypasses: UTF-16 (iconv) past ASCII filters; HTML-entity encode the path `file://&#x2F;etc&#x2F;passwd`; parameter-entity indirection to external bypass.dtd; XInclude parse="text" when DOCTYPE stripped.
- Impact: file read -> SSRF/IMDS cloud-cred theft -> RCE (expect/phar); severity high/critical with demonstrated impact.
- Bounty: n/a (reference, real scenarios).
- Lesson: demonstrate impact - /etc/passwd proves it, AWS creds or internal admin proves severity; expand testing beyond obvious XML endpoints (uploads, SOAP, content-type).
